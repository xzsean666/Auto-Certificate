---
name: ngx-cert-manager
description: >-
  Manage Nginx reverse proxies, Let's Encrypt SSL certificates, Cloudflare DNS-01
  wildcards, Bearer Token auth, LLM/SSE streaming optimization, and automated
  renewal via ngx-cert-manager. Use when deploying, auditing, rotating tokens,
  or troubleshooting Nginx sites or TLS certificates locally or over --ssh.
---

# ngx-cert-manager (Auto-Certificate) 核心运维技能手册 (Skill & Runbook)

> **适用对象**：DevOps 工程师、SRE、全栈开发者及各类自主 AI Agent（标准 Skill 入口亦同步位于 [`../../.agents/skills/ngx-cert-manager/SKILL.md`](../../.agents/skills/ngx-cert-manager/SKILL.md)）  
> **核心入口**：[`ngx-cert-manager`](../../ngx-cert-manager)（短别名：`ngx-cert`，兼容入口：[`main.sh`](../../main.sh)）

---

## 1. AI 代理执行契约 (AI Operational Contract — 必读)

当 AI 代理使用本工具或修改本仓库时，**必须严格遵守**：

1. **禁止无参数运行 TUI**：直接运行 `./ngx-cert-manager`（无参数且有 TTY）会进入 `tui_main_loop` 交互菜单导致阻塞。AI 必须始终传入明确子命令（`site` / `cert` / `token` / `nginx` / `timer` / `diagnose` / `remote`）。
2. **权限与配置前置**：
   - 本地修改 Nginx / Let's Encrypt / Systemd 需要 `root` / `sudo`。
   - 新克隆仓库若无 `config.env`，程序会自动回退读取 [`config.env.example`](../../config.env.example)；若需配置持久化 `CF_DNS_API_TOKEN`，先复制为 `config.env`。
   - **凭证隔离**：严禁将 `.tokens/*.token`（`chmod 600`）、`config.env` 或 `/etc/letsencrypt/cloudflare.ini` 提交到 Git 或打印到公开日志。
3. **DNS 阻塞与 Let's Encrypt 限流规避**：
   - 非交互模式下执行 `site add`（不带 `--dns-cf` 和 `--skip-dns-check`）时，若 DNS 未指向本机公网 IP，`domain_verify_dns` 会默认重试 `12 × 5s = 60s` 后返回退出码 **`3`**。
   - 测试或域名未切换时务必加 `--staging`（生产环境失败授权限流为 5 次/小时）；仅在明确预生成配置时加 `--skip-dns-check`；内网 / FRP / 80 端口受阻 / 泛域名场景使用 `--dns-cf`。
4. **禁止手写 `/etc/nginx/conf.d/<domain>.conf`**：始终通过 `site add` / `site delete` / `token update` 操作，确保 `.tmp` 预检（`nginx -t`）、`.backup` 快照与失败原子回滚有效。
5. **LLM Lua 注入副作用提醒**：`--optimize-llm` 会关闭缓冲、设 `600s` 超时和 `100m` 上传上限；若系统 Nginx 启用了 `lua_nginx_module` / OpenResty，还会自动向缺失 `reasoning_effort` 与 `"think": true` 的 JSON 请求体注入 `"reasoning_effort":"none"`。若后端是非 Chat 接口或严格校验 JSON Schema，请注意此行为。

---

## 2. 仓库架构与模块职责

```mermaid
flowchart TD
    User([用户/AI CLI 入口]) --> Entry[ngx-cert-manager / main.sh]
    Entry --> Remote{是否带 --ssh?}
    Remote -->|是| LibRemote[lib/remote.sh 远程无痕引擎]
    LibRemote -->|SCP流式传输 + SSH执行| RemoteHost[远端主机执行]
    Remote -->|否| Router[主路由解析器]

    Router --> LibEnv[lib/env.sh 系统与环境探测]
    Router --> LibUI[lib/ui.sh ANSI终端UI与大盘]
    Router --> LibNginx[lib/nginx.sh Nginx生命周期管理]
    Router --> LibDomain[lib/domain.sh DNS预检与端口自愈]
    Router --> LibCert[lib/cert.sh 证书签发与监控]
    Router --> LibProxy[lib/proxy.sh 反向代理与原子回滚]
    Router --> LibSystemd[lib/systemd.sh 定时续期守护]

    LibProxy --> Templates[templates/*.conf.tpl 模板渲染]
    LibCert --> AcmeHook[lib/nginx.sh: 000-default-acme.conf 穿透]
```

| 路径 | 模块名称 | 核心职责 |
| :--- | :--- | :--- |
| [`ngx-cert-manager`](../../ngx-cert-manager) | **统一入口** | CLI 参数解析、全局子命令分发、TUI 大盘控制台启动 |
| [`main.sh`](../../main.sh) | **兼容封装** | 向后兼容封装脚本，透传执行 `ngx-cert-manager` |
| [`config.env.example`](../../config.env.example) | **配置模板** | 默认目录、超时、Cloudflare Token、LLM 默认参数模板（本地可复制为 `config.env`） |
| [`lib/ui.sh`](../../lib/ui.sh) | **终端 UI** | ANSI 调色盘、横幅、加载动画、状态表格输出 |
| [`lib/env.sh`](../../lib/env.sh) | **环境探测** | OS 类型、Root 权限、IPv6 连通性、包管理器识别 |
| [`lib/nginx.sh`](../../lib/nginx.sh) | **Nginx 运维** | 服务启停、重载、语法测试、Stream 443 分流端口探测、全局 ACME 与 WebSocket Map 注入 |
| [`lib/domain.sh`](../../lib/domain.sh) | **DNS 与端口** | 多源公网 IP 嗅探、CIDR 精确匹配、DNS 核对、80 端口占用检测与释放 |
| [`lib/cert.sh`](../../lib/cert.sh) | **证书生命周期** | Webroot / Standalone / Cloudflare DNS-01 签发、吊销与大盘统计 |
| [`lib/proxy.sh`](../../lib/proxy.sh) | **反代引擎** | 站点增删改查、Bearer 鉴权生成与轮转、LLM 流式优化、原子替换与回滚 |
| [`lib/systemd.sh`](../../lib/systemd.sh) | **续期调度** | Systemd Timer / Service 注入与 Cron 降级守护 |
| [`lib/remote.sh`](../../lib/remote.sh) | **远程引擎** | 零依赖 SSH 远程免安装传输与临时环境自动清理 |
| [`templates/`](../../templates) | **配置模板** | `proxy-ssl.conf.tpl`、`proxy-http.conf.tpl`、`acme-global.conf.tpl` 等 |
| [`tests/run_all.sh`](../../tests/run_all.sh) | **测试套件** | 10 个沙箱测试套件（9 个模块单元测试 + 1 个端到端 E2E 集成测试） |

---

## 3. 运行模式与安装方式

1. **本地源码即用**：`sudo ./ngx-cert-manager site list`
2. **系统级安装**：`sudo make install`（卸载：`sudo make uninstall`），安装后可用全局 `ngx-cert-manager` 或 `ngx-cert`
3. **Debian / Ubuntu 打包**：`make deb && sudo dpkg -i dist/ngx-cert-manager_1.0.0_all.deb && sudo apt-get install -f`
4. **远程无痕运维**：`./ngx-cert-manager --ssh root@<host>[:port] -i ~/.ssh/id_rsa diagnose`（或 `remote <user@host> ...`）

---

## 4. CLI 核心命令速查表

### 4.1 站点反向代理管理 (`site`)

| 命令 | 参数说明 | 典型用途 |
| :--- | :--- | :--- |
| `site add` | `--domain <domain>` *(必填)*<br>`--upstream <target>` *(必填：`IP:端口`、`https://...` 或 `unix:/path.sock:`)*<br>`--email <email>` *(CLI 非交互缺省为 `admin@<domain>`)*<br>`--hsts` / `--no-hsts` *(默认开启)*<br>`--ws` / `--no-ws` *(WebSocket 升级头，默认开启)*<br>`--body-size <size>` *(默认 `50m`；LLM 模式默认 `100m`)*<br>`--https-port <port>` *(默认 `auto` 自动检测 443 分流，否则 `443`)*<br>`--webroot` / `--dns-cf` / `--cf-token <token>`<br>`--no-ssl` \| `--http-only` *(纯 HTTP 80 端口反代)*<br>`--skip-dns-check` / `--staging`<br>`--auth-bearer [token]` \| `--gen-bearer` *(启用 Bearer 鉴权)*<br>`--optimize-llm` \| `--llm` *(LLM 600s 超时 + SSE 无缓冲流式)*<br>`--timeout <duration>` *(需带单位，如 `600s`、`1200s`)* | 一键完成 DNS 预检、证书申请、配置生成与原子重载 |
| `site list` | 无 | 查看所有站点、上游地址、SSL 剩余天数、HSTS 与 LLM 状态 |
| `site get` | `--domain <domain>` | 查看指定站点的 Nginx 配置及关联 Token |
| `site update-bearer` | `--domain <domain>` *(必填)*、`--token <token>` \| `--gen-bearer` \| `--remove` | 热更新、轮转或移除 Bearer Token |
| `site delete` | `--domain <domain>`、`--delete-cert` *(可选吊销证书)* | 归档配置至 `.backup/` 并平滑重载 Nginx |

### 4.2 证书 (`cert`)、凭证 (`token`)、Nginx (`nginx`)、定时 (`timer`) 与体检 (`diagnose`)

- **`cert issue`**：`--domain <domain>` *(必填)*、`--email <email>` *(必填)*、`--webroot` \| `--standalone` \| `--dns-cf`、`--cf-token <token>`、`--staging`、`--force`
- **`cert list`** / **`cert renew`** (`--dry-run` / `--force`) / **`cert revoke`** (`--domain <domain>`)
- **`token list`** / **`token get --domain <d>`** / **`token update --domain <d> [--token <t> | --remove]`** / **`token delete --domain <d>`**
- **`nginx`**：`status` \| `install` \| `test` \| `reload` \| `start` \| `stop` \| `restart` \| `bootstrap`
- **`timer`**：`setup` \| `status` \| `trigger` \| `logs`
- **`diagnose`**：全栈体检（OS/IPv6、Nginx 状态与 `nginx -t`、公网 IPv4/IPv6、80 端口占用、续期守护状态）

---

## 5. 标准 AI 工作流与验证闭环

```mermaid
flowchart TD
    Step1[1. 检查目录与 config.env] --> Step2[2. 环境体检: sudo ngx-cert diagnose]
    Step2 --> Step3{任务类型}
    Step3 -->|新增站点| Step4[组装 site add 非交互参数]
    Step3 -->|证书/续期| Step5[cert issue / cert renew / timer logs]
    Step3 -->|鉴权轮转| Step6[token update / token get]

    Step4 --> StepTest{测试或域名未解析?}
    StepTest -->|是| StepStaging[追加 --staging 与按需 --skip-dns-check / --dns-cf]
    StepTest -->|否| StepProd[执行正式命令]

    StepStaging --> StepVerify[3. 验证: nginx test + site get + curl]
    StepProd --> StepVerify
```

**验证阶段命令模板**：
```bash
# 1. 校验 Nginx 语法
sudo ./ngx-cert-manager nginx test

# 2. 检查生成的配置
sudo ./ngx-cert-manager site get --domain <domain>

# 3. 验证 HTTP/HTTPS 连通性与 Bearer 拦截 (若开启鉴权)
TOKEN="$(sudo ./ngx-cert-manager token get --domain <domain> | awk -F'Token: ' '/Token:/{print $2}')"
curl -s -o /dev/null -w "no_auth=%{http_code}\n" -H "Host: <domain>" http://127.0.0.1/
curl -s -o /dev/null -w "with_auth=%{http_code}\n" -H "Host: <domain>" -H "Authorization: Bearer ${TOKEN}" http://127.0.0.1/

# 4. 若修改了仓库代码，必须执行全量检查
make lint && bash tests/run_all.sh
```

---

## 6. 故障排查速查

| 症状现象 | 根本原因 | 解决办法 |
| :--- | :--- | :--- |
| `[emerg] (97: Address family not supported by protocol)` | 容器/VPS 无 IPv6 地址却监听了 `[::]` | `lib/env.sh` 自动探测 `HAS_IPV6`；用 `ngx-cert site add` 重新生成即可 |
| 80 端口占用报错 | Apache2 / Caddy / Node 占用 80 端口 | 运行 `ngx-cert diagnose` 定位 PID；或改用 `--dns-cf` |
| `too many failed authorizations` | 1 小时内正式环境失败达 5 次被限流 | 切换 `--staging` 排查 DNS 与防火墙，1 小时后再签正式证书 |
| DNS 预检等待 60 秒后退出码 `3` | 非交互模式域名未指向本机公网 IP | 检查 A 记录、改用 `--dns-cf`，或确认意图后加 `--skip-dns-check` |
| LLM 流式卡顿 / 60s 报 504 | 默认缓冲开启与 60s 读写超时 | 启用 `--optimize-llm`（600s 超时 + 关闭缓冲），长推理可配 `--timeout 1200s` |

---

## 7. 扩展文档索引

- 完整命令行参数字典：[CLI_REFERENCE.md](../CLI_REFERENCE.md)
- 全场景部署与选型决策指南：[FULL_SCENARIOS_GUIDE.md](../FULL_SCENARIOS_GUIDE.md)
- 内网穿透与泛域名实战手册：[INTRANET_FRP_WILDCARD_GUIDE.md](../INTRANET_FRP_WILDCARD_GUIDE.md)
- 内部架构设计与技术规范：[ARCHITECTURE.md](ARCHITECTURE.md)
- AI Agent 规范与任务驱动协议：[AI_AGENT_PROMPT.md](AI_AGENT_PROMPT.md)
- 生产实战场景脚本示例集：[examples/README.md](../../examples/README.md)
