---
name: ngx-cert-manager
description: >-
  Auto-Certificate (ngx-cert-manager) 核心运维技能与实战全景手册。
  指导人类工程师与 AI 代理快速部署、配置、审查与排障 Nginx 反向代理、
  Let's Encrypt / ACME 证书生命周期、Cloudflare DNS-01 泛域名签发、
  Bearer Token 鉴权防护、LLM/SSE 流式优化以及自动续期守护进程。
---

# ngx-cert-manager (Auto-Certificate) 核心运维技能手册 (Skill & Runbook)

> **适用对象**：DevOps 工程师、SRE、全栈开发者及各类自主 AI Agent（如 Antigravity / Claude Code / Cursor 等）  
> **仓库定位**：Linux 生产环境下轻量级、模块化、零冗余常驻守护进程的 Nginx & Let's Encrypt 一体化管理套件  
> **核心入口**：[ngx-cert-manager](file:///ssd0/git/Auto-Certificate/ngx-cert-manager)（简短别名：`ngx-cert`，兼容入口：[main.sh](file:///ssd0/git/Auto-Certificate/main.sh)）

---

## 1. 技能定位与核心价值 (Skill Overview)

在现代云原生与生产服务器运维中，管理 SSL 证书和 Nginx 反向代理通常面临以下痛点：
1. **Certbot 官方工具**：依赖 Python/Snap，占用较大，仅修改现有 conf，易破坏原本复杂的 Nginx 规则；
2. **NPM (Nginx Proxy Manager) / 1Panel**：强依赖 Docker、MySQL、Node.js 与额外 Web 端口，属于黑盒管理且增加暴露面；
3. **acme.sh**：纯 Shell 但不负责 Nginx 站点配置模板生成、HSTS 强化、WebSocket 升级与故障回滚；
4. **频繁触发限流**：DNS 解析未生效或端口被占时直接向 CA 申请，触发 Let's Encrypt 5次/小时失败惩罚；
5. **IPv6 内核崩溃**：在部分未启用 IPv6 的 VPS/容器中，Nginx 默认生成 `[::]:80` 监听导致整个 Web 服务崩溃。

**`ngx-cert-manager` 的自愈防护矩阵：**
- 🛡️ **DNS 预检与防爆破**：多源公网 IP 嗅探 + DNS 实时核对，未生效前阻断申请并支持轮询等待。
- 🛡️ **IPv6 动态嗅探防崩溃**：自动识别系统是否支持 IPv6，若不支持则自动剔除 `[::]` 监听指令。
- 🛡️ **80 端口冲突自愈**：扫描占用 80 端口的非 Nginx 进程（Apache2 / Caddy / Node），提供一键清理释放。
- 🛡️ **配置事务机制与原子回滚**：遵循「快照备份 -> `.tmp` 预写入 -> `nginx -t` 测试 -> 成功原子替换 / 失败秒级还原」。
- 🛡️ **HTTP/2 版本自适应**：Nginx >= 1.25.1 自动采用 `http2 on;`，旧版采用 `listen 443 ssl http2;`。
- 🛡️ **Systemd Timer 抖动续期**：默认注入 `RandomizedDelaySec=3600` 随机打散续期流量，防止并发冲击 CA。
- 🛡️ **原生无痕 SSH 代理**：`--ssh user@host` 本地动态打包传输，执行完毕后 `trap` 自动销毁临时文件。

---

## 2. 仓库架构与模块职责 (Repository Architecture)

```mermaid
flowchart TD
    User([用户/AI CLI / TUI 入口]) --> Entry[ngx-cert-manager / main.sh]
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

### 关键文件索引与职责

| 路径 | 模块名称 | 核心职责 |
| :--- | :--- | :--- |
| [ngx-cert-manager](file:///ssd0/git/Auto-Certificate/ngx-cert-manager) | **统一入口** | CLI 参数解析、全局子命令分发、TUI 大盘控制台启动 |
| [main.sh](file:///ssd0/git/Auto-Certificate/main.sh) | **兼容封装** | 向后兼容封装脚本，透传执行 `ngx-cert-manager` |
| [config.env](file:///ssd0/git/Auto-Certificate/config.env) | **全局配置** | 默认目录、重试次数、超时时长、Cloudflare Token 等全局变量 |
| [lib/ui.sh](file:///ssd0/git/Auto-Certificate/lib/ui.sh) | **终端 UI** | ANSI 调色盘、横幅、加载动画、状态表格输出 |
| [lib/env.sh](file:///ssd0/git/Auto-Certificate/lib/env.sh) | **环境探测** | OS 类型、Root 权限、IPv6 连通性、包管理器识别 |
| [lib/nginx.sh](file:///ssd0/git/Auto-Certificate/lib/nginx.sh) | **Nginx 运维** | 服务启停、重载、语法测试、全局 ACME 与 WebSocket Map 注入 |
| [lib/domain.sh](file:///ssd0/git/Auto-Certificate/lib/domain.sh) | **DNS 与端口** | 多源公网 IP 嗅探、DNS 记录核对、80 端口占用检测与释放 |
| [lib/cert.sh](file:///ssd0/git/Auto-Certificate/lib/cert.sh) | **证书生命周期** | Webroot / Standalone / Cloudflare DNS-01 签发、吊销与大盘统计 |
| [lib/proxy.sh](file:///ssd0/git/Auto-Certificate/lib/proxy.sh) | **反代引擎** | 站点增删改查、Bearer 鉴权生成、LLM 流式优化、原子替换与回滚 |
| [lib/systemd.sh](file:///ssd0/git/Auto-Certificate/lib/systemd.sh) | **续期调度** | Systemd Timer / Service 注入与 Cron 降级守护 |
| [lib/remote.sh](file:///ssd0/git/Auto-Certificate/lib/remote.sh) | **远程引擎** | 零依赖 SSH 远程免安装传输与临时环境自动清理 |
| [templates/](file:///ssd0/git/Auto-Certificate/templates) | **配置模板** | Nginx 反代配置 (`proxy-ssl.conf.tpl`, `proxy-http.conf.tpl`) 及全局规则 |
| [tests/run_all.sh](file:///ssd0/git/Auto-Certificate/tests/run_all.sh) | **测试套件** | 9 个模块单元测试与端到端集成沙箱测试 |

---

## 3. 运行模式与快速上手 (Quick Start)

### 模式 1：本地源码即用模式 (免安装，推荐测试/临时运维)
```bash
git clone https://github.com/xzsean666/Auto-Certificate.git
cd Auto-Certificate

# 启动 TUI 交互式图形控制大盘
sudo ./ngx-cert-manager

# 或直接调用 CLI 命令
sudo ./ngx-cert-manager site list
```

### 模式 2：系统级一键安装 (`make install`)
```bash
sudo make install

# 安装后全局可使用长命令或短别名：
sudo ngx-cert-manager site list
sudo ngx-cert cert list
```
*卸载命令：`sudo make uninstall`*

### 模式 3：Debian / Ubuntu 软件包安装 (`.deb` / APT)
```bash
make deb
sudo dpkg -i dist/ngx-cert-manager_1.0.0_all.deb
sudo apt-get install -f
```

### 模式 4：远程免安装无痕运维 (`--ssh`)
从本地笔记本直接远程管理任意 Linux 服务器，无需在远端提前装本仓库：
```bash
./ngx-cert-manager --ssh root@203.0.113.10 site list
./ngx-cert-manager --ssh root@203.0.113.10 -i ~/.ssh/id_rsa diagnose
```

---

## 4. CLI 核心命令速查表 (CLI Reference Cheatsheet)

### 4.1 站点反向代理管理 (`site`)

| 命令 | 参数说明 | 典型用途 |
| :--- | :--- | :--- |
| `site add` | `--domain <domain>` (必填)<br>`--upstream <target>` (必填，IP:端口 或 `unix:/path.sock:`)<br>`--email <email>` (证书联系邮箱)<br>`--hsts` / `--no-hsts` (开启/关闭 HSTS 头部)<br>`--ws` / `--no-ws` (开启/关闭 WebSocket 协议升级)<br>`--body-size <size>` (请求体上限，默认 50m)<br>`--dns-cf` (使用 Cloudflare DNS-01 验证)<br>`--cf-token <token>` (指定 CF API Token)<br>`--skip-dns-check` (跳过 DNS 解析预检)<br>`--staging` (使用 Let's Encrypt 沙箱测试环境)<br>`--no-ssl` / `--http-only` (纯 HTTP 80 端口反代)<br>`--auth-bearer [token]` / `--gen-bearer` (启用 Bearer 鉴权)<br>`--optimize-llm` / `--llm` (开启大模型 600s 超时与 SSE 流式秒推)<br>`--timeout <sec>` (自定义代理超时时长) | 一键完成 DNS 预检、申请证书、生成安全配置并平滑加载 |
| `site list` | 无 | 查看所有已配置站点、上游地址、SSL 状态及安全特性 |
| `site get` | `--domain <domain>` | 查看指定站点的生效 Nginx 配置文件内容 |
| `site delete` | `--domain <domain>`<br>`--delete-cert` (可选：同时吊销对应证书) | 安全卸载站点并平滑重载 Nginx |
| `site update-bearer` | `--domain <domain>`<br>`--token <token>` (可选，默认自动重新生成)<br>`--remove` (移除鉴权恢复透传) | 热更新或轮转指定域名的 Bearer Token |

### 4.2 证书全生命周期管理 (`cert`)

| 命令 | 参数说明 | 典型用途 |
| :--- | :--- | :--- |
| `cert issue` | `--domain <domain>` (必填)<br>`--email <email>` (必填)<br>`--webroot` (默认零中断)<br>`--standalone` (独立模式)<br>`--dns-cf` (Cloudflare API 验证)<br>`--cf-token <token>`<br>`--staging` (沙箱演练，不计限额)<br>`--force` (强制重新签发) | 单独签发 SSL 证书（不创建反代配置） |
| `cert list` | 无 | 查看所有受管证书看板、剩余有效天数与 🟢/🟡/🔴 三级预警 |
| `cert renew` | `--dry-run` (演练模拟)<br>`--force` (强制续期全部证书) | 扫描证书有效期（剩余 <=30 天时自动续期并重载 Nginx） |
| `cert revoke` | `--domain <domain>` | 吊销并清理对应证书产物 |

### 4.3 Bearer Token 凭证全生命周期管理 (`token`)

| 命令 | 参数说明 | 典型用途 |
| :--- | :--- | :--- |
| `token list` | 无 | 查看所有由本套件受管的 Bearer Token 绑定列表 |
| `token get` | `--domain <domain>` | 检索指定域名的当前有效 Bearer Token |
| `token update` | `--domain <domain>`<br>`--token <token>` / `--remove` | 轮转新 Token 或移除鉴权 |
| `token delete` | `--domain <domain>` | 删除指定域名的 Token 保护 |

### 4.4 Nginx 运维控制 (`nginx`)

| 命令 | 说明 |
| :--- | :--- |
| `nginx status` | 查看 Nginx 安装状态、版本号及当前运行进程 |
| `nginx test` | 执行 `nginx -t` 测试全局语法正确性 |
| `nginx reload` | 平滑热重载 Nginx（前置严格语法自检） |
| `nginx bootstrap` | 初始化 `/etc/nginx/conf.d/` 下的全局 ACME 穿透与 WebSocket Map 规则 |
| `nginx start / stop / restart` | 控制 Nginx 系统服务 |

### 4.5 定时守护与体检 (`timer` / `diagnose`)

| 命令 | 说明 |
| :--- | :--- |
| `timer setup` | 注册并激活 Systemd Timer（自动附带 1 小时随机抖动）或 Cron 续期守护 |
| `timer status` | 查看当前续期守护任务状态及下次预计触发时间 |
| `timer trigger` | 立即手动触发一次续期扫描与测试 |
| `timer logs` | 实时查看续期守护审计日志 |
| `diagnose` | 执行全栈体检：系统网络、公网 IPv4/IPv6、80/443 端口占用与 Nginx 语法 |

---

## 5. 经典生产场景实战配方 (Production Recipes)

### 配方 1：标准生产 HTTPS 反向代理 (零停机 + HSTS + WebSocket)
适用场景：外部公网直连源站，标准 API 或前端应用。
```bash
sudo ngx-cert site add \
  --domain api.example.com \
  --upstream 127.0.0.1:3000 \
  --email admin@example.com \
  --hsts \
  --ws
```

### 配方 2：大模型 (LLM/AI) 专项流式反代 + Bearer 鉴权
适用场景：本地部署 Ollama / vLLM / FastChat / LMDeploy 等无鉴权服务，需要对外暴露并确保实时 SSE 打字机流式输出、不断流。
```bash
sudo ngx-cert site add \
  --domain llm.example.com \
  --upstream 127.0.0.1:11434 \
  --email admin@example.com \
  --optimize-llm \
  --gen-bearer
```
*生效效果*：
- 自动生成高强度 Token 保存在 `.tokens/llm.example.com.token`（权限 600，且已被 `.gitignore`）。
- 自动开启 `proxy_buffering off;`、`proxy_cache off;`、`chunked_transfer_encoding on;`、`tcp_nodelay on;`，消除客户端流式卡顿。
- 超时自动提升至 600 秒（支持使用 `--timeout 1200s` 进一步调大），杜绝长推理思考（Thinking）断流。

### 配方 3：Cloudflare CDN 小黄云代理 (纯 HTTP 80 端口反代)
适用场景：域名接入了 Cloudflare 并且开启了代理（小黄云），Cloudflare 开启 Flexible SSL。
```bash
sudo ngx-cert site add \
  --domain cf.example.com \
  --upstream 127.0.0.1:3000 \
  --no-ssl
```

### 配方 4：内网机器 / FRP 穿透 / 泛域名证书 (Cloudflare DNS-01 验证)
适用场景：源站没有公网 IP、仅通过 FRP 反代，或需要申请泛域名证书 `*.example.com`。
```bash
# 传入 Cloudflare API Token (需具有 Zone.DNS 编辑权限)
sudo ngx-cert site add \
  --domain frp.example.com \
  --upstream 127.0.0.1:8080 \
  --email admin@example.com \
  --dns-cf \
  --cf-token "Your_Cloudflare_API_Token"
```

### 配方 5：Unix Domain Socket (UDS) 高性能进程反代
适用场景：后端为 Python Gunicorn/Uvicorn 或 PHP-FPM，通过 Unix Socket 通信提升吞吐并降低网络协议栈开销。
```bash
sudo ngx-cert site add \
  --domain py.example.com \
  --upstream "unix:/run/gunicorn.sock:" \
  --email admin@example.com
```

### 配方 6：零停机轮转 Bearer Token
```bash
# 自动生成新 Token 替换旧 Token，并热重载 Nginx
sudo ngx-cert token update --domain llm.example.com

# 查看当前生效的 Token
sudo ngx-cert token get --domain llm.example.com
```

---

## 6. AI 代理实操与决策准则 (AI Agent Operational Guidelines)

当 AI 代理（如当前 Assistant）接手涉及本仓库、Nginx 运维或证书管理的任务时，**必须严格遵守以下执行协议**：

### 6.1 AI 标准执行工作流 (Standard AI Workflow)

```mermaid
flowchart TD
    Step1[1. 识别需求与工作区检查] --> Step2[2. 环境诊断: ngx-cert diagnose]
    Step2 --> Step3{需求类型}
    Step3 -->|新增/修改站点| Step4[组装 site add 参数]
    Step3 -->|续期/排障| Step5[执行 cert renew / timer logs]
    Step3 -->|更新鉴权| Step6[执行 token update / get]

    Step4 --> StepTest{是否在测试环境或未解析域名?}
    StepTest -->|是| StepStaging[务必带上 --staging 演练]
    StepTest -->|否| StepProd[执行正式命令]

    StepStaging --> StepVerify[验证阶段: nginx -t + curl 测试]
    StepProd --> StepVerify
    StepVerify --> StepReport[记录并输出状态]
```

### 6.2 AI 黄金守则 (Golden Rules for AI Agents)

1. **绝对禁止盲目手写 `/etc/nginx/conf.d/<domain>.conf`**：
   - 始终优先调用 `ngx-cert site add` 或 `ngx-cert site delete` 命令；
   - 本套件拥有原子替换与 `.tmp` 回滚机制，手工直接改写极易遗漏 `000-default-acme.conf` 穿透规则或破坏 HTTP/2 语法自适应。
2. **测试与演练必须优先使用 `--staging`**：
   - 如果用户尚未将 DNS 切换过来，或者你在测试脚本逻辑，**必须**追加 `--staging` 参数。
   - 严禁向 Let's Encrypt 生产服务器反复发起失败的验证请求，否则会触发每小时 5 次的严厉限流封禁！
3. **安全凭证防护隔离**：
   - 生成的 Bearer Token 文件位于 `.tokens/*.token`，文件权限已锁为 `600`；
   - 严禁将 `.tokens/` 内容输出至用户未授权的公共日志中，严禁将其 Git 提交。
4. **修改后强制自检**：
   - 任何涉及 Nginx 操作完成后，AI 必须通过 `sudo ngx-cert-manager nginx test` 或 `nginx -t` 进行确认，确保退出码为 0。
5. **单元测试与回归测试验证**：
   - 若修改了 `lib/*.sh` 或 `ngx-cert-manager` 源码，必须运行：
     ```bash
     bash tests/run_all.sh
     ```
   - 验证所有 9 个单元测试及 E2E 集成测试全部 PASS。

---

## 7. 故障排查与自愈矩阵 (Troubleshooting & FAQs)

| 症状现象 | 根本原因 | 自愈与解决办法 |
| :--- | :--- | :--- |
| **Nginx 报 `[emerg] (97: Address family not supported by protocol)`** | 容器/VPS 内核未分配 IPv6 地址，但配置中写入了 `listen [::]:80;` | 本套件 `lib/env.sh` 会自动检测 IPv6 支持。若为手动配置，调用 `ngx-cert site add` 重新生成即可自动剔除 `[::]`。 |
| **80 端口占用报错** | Apache2 / Caddy / Node 抢占了 80 端口 | 运行 `ngx-cert diagnose` 查看占用 PID；`lib/domain.sh` 提供智能释放引导。 |
| **Let's Encrypt 报 `too many failed authorizations`** | 1 小时内向正式环境请求失败达到 5 次，被 CA 临时拉黑 | 切换为 `--staging` 进行调试，排查 DNS 解析、防火墙 80 端口是否放行；待测试通过后等待 1 小时重试生产签发。 |
| **LLM 实时打字机流式卡顿、分块延迟** | Nginx 默认启用了响应缓冲 (`proxy_buffering on;`) | 使用 `site add` 时指定 `--optimize-llm`，套件会自动写入 `proxy_buffering off;` 及关闭快照缓存。 |
| **LLM 思考或生成超过 60 秒报错 504 Gateway Timeout** | 默认代理读写超时为 60 秒 | 使用 `--optimize-llm`（默认 600s）或追加 `--timeout 1200s`。 |
| **配置错误导致 Nginx 挂掉** | 修改配置后语法校验未通过 | 本套件的 `proxy_render_and_reload` 在替换前会先写入 `.tmp` 并跑 `nginx -t`，若失败立即终止并恢复原有 `.backup`，保障业务零停机。 |

---

## 8. 扩展阅读与完整文档索引 (Documentation Index)

- 📖 **完整命令行参数字典**：[CLI_REFERENCE.md](file:///ssd0/git/Auto-Certificate/docs/CLI_REFERENCE.md)
- 📚 **全场景部署与选型决策指南**：[FULL_SCENARIOS_GUIDE.md](file:///ssd0/git/Auto-Certificate/docs/FULL_SCENARIOS_GUIDE.md)
- 🌐 **内网穿透与泛域名实战手册**：[INTRANET_FRP_WILDCARD_GUIDE.md](file:///ssd0/git/Auto-Certificate/docs/INTRANET_FRP_WILDCARD_GUIDE.md)
- 🏗️ **内部架构设计与技术规范**：[ARCHITECTURE.md](file:///ssd0/git/Auto-Certificate/docs/AI/ARCHITECTURE.md)
- 🤖 **AI Agent 规范与任务驱动协议**：[AI_AGENT_PROMPT.md](file:///ssd0/git/Auto-Certificate/docs/AI/AI_AGENT_PROMPT.md)
- 💻 **生产实战场景脚本示例集**：[README.md](file:///ssd0/git/Auto-Certificate/examples/README.md)
