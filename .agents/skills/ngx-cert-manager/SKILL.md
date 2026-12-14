---
name: ngx-cert-manager
description: >-
  Manage Nginx reverse proxies, Let's Encrypt SSL certificates, Cloudflare DNS-01
  wildcards, Bearer Token auth, LLM/SSE streaming optimization, and automated
  renewal via ngx-cert-manager. Use when deploying, auditing, rotating tokens,
  or troubleshooting Nginx sites or TLS certificates locally or over --ssh.
---

# ngx-cert-manager Operations Skill

> **Entrypoint**: `./ngx-cert-manager` (installed alias: `ngx-cert`, legacy wrapper: `./main.sh`)  
> **Scope**: Linux production Nginx reverse-proxy & Let's Encrypt lifecycle management (local or agentless `--ssh`).

---

## 1. AI Execution Contract (Read Before Running Commands)

1. **Never invoke the TUI interactively**: Always pass explicit subcommands (`site`, `cert`, `token`, `nginx`, `timer`, `diagnose`, `remote`). Running `./ngx-cert-manager` with no arguments on a TTY enters `tui_main_loop`.
2. **Check privileges & config first**:
   - Local `site add`, `cert`, `nginx`, and `timer` mutations need `root` / `sudo` (writing `/etc/nginx/conf.d/` and `/etc/letsencrypt/`).
   - If `config.env` does not exist in a fresh checkout, copy `config.env.example` to `config.env` before editing secrets or running `install.sh` / `--ssh` with Cloudflare tokens (`ngx-cert-manager` also falls back to `config.env.example` automatically).
   - Never print or commit `.tokens/*.token` (`chmod 600`), `config.env`, or `/etc/letsencrypt/cloudflare.ini`.
3. **Avoid the 60s DNS timeout & CA rate limits**:
   - Without `--dns-cf` or `--skip-dns-check`, `site add` checks DNS A-records against public IPv4. In non-interactive shells, mismatched DNS retries `DNS_MAX_RETRIES * DNS_RETRY_INTERVAL` (default `12 * 5s = 60s`) and exits with code **`3`**.
   - Always pass `--staging` when testing issuance or when DNS/ports are unverified. Let's Encrypt production allows only 5 failed authorizations per hour.
   - Use `--dns-cf` (with `CF_DNS_API_TOKEN` in `config.env` or `--cf-token`) for NAT/intranet/FRP hosts, blocked port 80, Cloudflare Full (Strict), or wildcard (`*.example.com`) certs.
4. **Never hand-edit `/etc/nginx/conf.d/<domain>.conf`**: Use `site add`, `site delete`, or `token update` / `site update-bearer` so `.tmp` pre-checks (`nginx -t`), `.backup` snapshots, and atomic rollback stay intact.
5. **Check LLM Lua side-effects**: `--optimize-llm` disables buffering, sets `600s` timeouts and `100m` body size, and—**only if Nginx is built with `lua_nginx_module` / OpenResty**—injects `"reasoning_effort":"none"` into JSON request bodies lacking `reasoning_effort` or `"think": true`. Verify the upstream API accepts that field (or omit Lua-enabled Nginx for non-chat endpoints).

---

## 2. Standard AI Workflow

1. **Diagnose**:
   ```bash
   sudo ./ngx-cert-manager diagnose
   ```
   *(Or remotely: `./ngx-cert-manager --ssh root@<host>[:port] -i <key_path> diagnose`)*
2. **Execute non-interactive CLI command** (pick scenario below).
3. **Verify**:
   - Nginx syntax: `sudo ./ngx-cert-manager nginx test`
   - Rendered site config: `sudo ./ngx-cert-manager site get --domain <domain>`
   - Endpoint check:
     - HTTPS site: `curl -I https://<domain>`
     - HTTP-only (`--no-ssl`): `curl -I http://<domain>`
     - Bearer-protected site:
       ```bash
       TOKEN="$(sudo ./ngx-cert-manager token get --domain <domain> | awk -F'Token: ' '/Token:/{print $2}')"
       # Expect 401 without token, 200 (or upstream status) with Bearer token
       curl -s -o /dev/null -w "%{http_code}\n" -H "Host: <domain>" http://127.0.0.1/
       curl -s -o /dev/null -w "%{http_code}\n" -H "Host: <domain>" -H "Authorization: Bearer ${TOKEN}" http://127.0.0.1/
       ```
4. **If modifying repository code (`ngx-cert-manager`, `lib/*.sh`, `templates/*`)**:
   ```bash
   make lint && bash tests/run_all.sh
   ```
   All 10 test suites (9 unit suites + 1 E2E sandbox suite) must pass.

---

## 3. CLI Subcommands Reference

### `site` — Reverse Proxy Lifecycle
| Command | Flags | Notes |
| :--- | :--- | :--- |
| `site add` | `--domain <domain>` *(required)*<br>`--upstream <target>` *(required: `host:port`, `https://...`, or `unix:/path.sock:`)*<br>`--email <email>` *(defaults to `admin@<domain>` in CLI)*<br>`--hsts` / `--no-hsts` *(default: on)*<br>`--ws` / `--no-ws` *(WebSocket upgrade headers; default: on)*<br>`--body-size <size>` *(default: `50m`; LLM mode default: `100m`)*<br>`--https-port <port>` *(default: `auto` detects `stream` 443 multiplex, else `443`)*<br>`--webroot` / `--dns-cf` / `--cf-token <token>`<br>`--no-ssl` \| `--http-only` *(HTTP port 80 only)*<br>`--skip-dns-check` / `--staging`<br>`--auth-bearer [token]` \| `--gen-bearer`<br>`--optimize-llm` \| `--llm` / `--timeout <duration>` *(with unit, e.g. `600s`, `1200s`)* | Atomic write + `nginx -t` + reload |
| `site list` | — | Lists sites, upstream, SSL days, HSTS, LLM flag |
| `site get` | `--domain <domain>` | Prints active `.conf` (and `.tokens/<domain>.token` if present) |
| `site update-bearer` | `--domain <domain>` *(required)*<br>`--token <token>` \| `--gen-bearer` \| `--remove` | Hot-rotates or strips Bearer auth |
| `site delete` | `--domain <domain>`, `--delete-cert` *(optional)* | Archives `.conf` to `.backup/` and reloads |

### `cert`, `token`, `nginx`, `timer`, `diagnose`, `remote`
- **`cert issue`**: `--domain <domain>` *(required)*, `--email <email>` *(required)*, `--webroot` | `--standalone` | `--dns-cf`, `--cf-token <token>`, `--staging`, `--force`
- **`cert list`** | **`cert renew`** (`--dry-run`, `--force`) | **`cert revoke`** (`--domain <domain>`)
- **`token list`** | **`token get --domain <d>`** | **`token update --domain <d> [--token <t> | --remove]`** | **`token delete --domain <d>`**
- **`nginx`**: `status` | `install` | `test` | `reload` | `start` | `stop` | `restart` | `bootstrap`
- **`timer`**: `setup` | `status` | `trigger` | `logs`
- **`diagnose`**: Checks OS, IPv6, Nginx status/`nginx -t`, public IPv4/IPv6, port 80 conflicts, timer status.
- **Remote execution**: Global flags `--ssh <user@host[:port]>` and `--ssh-key` / `-i <key_file>`, or `remote <user@host> [subcommand...]`.

---

## 4. Common Production Recipes

```bash
# 1. Standard HTTPS proxy (Webroot)
sudo ngx-cert site add --domain api.example.com --upstream 127.0.0.1:3000 --email admin@example.com

# 2. LLM/AI streaming proxy + auto-generated Bearer token + 1200s timeout
sudo ngx-cert site add --domain llm.example.com --upstream 127.0.0.1:11434 --email admin@example.com --optimize-llm --timeout 1200s --gen-bearer

# 3. Cloudflare Proxied (Flexible SSL, HTTP port 80 only)
sudo ngx-cert site add --domain cf.example.com --upstream 127.0.0.1:3000 --no-ssl

# 4. Wildcard cert + intranet/FRP service via Cloudflare DNS-01
sudo ngx-cert cert issue --domain "*.example.com" --email admin@example.com --dns-cf --cf-token "<CF_TOKEN>"
sudo ngx-cert site add --domain app.example.com --upstream 127.0.0.1:8080 --dns-cf --cf-token "<CF_TOKEN>"

# 5. Unix Domain Socket upstream
sudo ngx-cert site add --domain py.example.com --upstream "unix:/run/gunicorn.sock:" --email admin@example.com

# 6. Zero-downtime Bearer token rotation
sudo ngx-cert token update --domain llm.example.com
```

---

## 5. Deep Reference Docs (Relative Paths)

- Full CLI parameter dictionary: [docs/CLI_REFERENCE.md](../../../docs/CLI_REFERENCE.md)
- Topology & scenario decision guide: [docs/FULL_SCENARIOS_GUIDE.md](../../../docs/FULL_SCENARIOS_GUIDE.md)
- Intranet / FRP / wildcard guide: [docs/INTRANET_FRP_WILDCARD_GUIDE.md](../../../docs/INTRANET_FRP_WILDCARD_GUIDE.md)
- Architecture & templates: [docs/AI/ARCHITECTURE.md](../../../docs/AI/ARCHITECTURE.md)
- Example scripts: [examples/README.md](../../../examples/README.md)
