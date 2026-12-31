# Hunt Checklist — CVE-2026-81735 IoC Sweep (under one hour per host)

Standalone forensic-triage checklist for any host that ran the UI-TARS
MCP servers (`mcp-http-server`, `@agent-infra/mcp-server-commands`,
`@agent-infra/mcp-server-filesystem`, `@agent-infra/mcp-server-browser`)
in HTTP mode. Work top to bottom. **Preserve evidence (Step 2 of
`REMEDIATION.md`) before you clean anything up.** Any "YES" in the Flag
column means: preserve evidence and escalate to incident response.

Host: ______________________  OS user account: ______________
Admin performing check: ______________________  Date/time: ______________

## 1. Exposure (10 min)

| # | Check | Flag if… |
|---|---|---|
| 1.1 | Was any of these servers ever started with `--port` (HTTP mode) on this host? | YES — continue this sheet |
| 1.2 | Listening socket (now or in logs/configs) bound to `*`, `[::]`, or `0.0.0.0` rather than `127.0.0.1`? | YES — network-reachable shell existed |
| 1.3 | Installed versions at or below `mcp-http-server` 1.2.4 / servers 1.2.29 during the exposure? | YES — vulnerable default in the exposure window |
| 1.4 | Host reachable from other machines (LAN, VPN, shared dev server, port-forward)? | YES — treat as externally exposed |

## 2. Processes and persistence (15 min)

| # | Check | Flag if… |
|---|---|---|
| 2.1 | Any node/server processes running that you did not start and cannot attribute? | Any hit |
| 2.2 | Cron entries, systemd units, launchd agents, or login/startup items added or changed that no one owns? | Any unexplained entry |
| 2.3 | Shell history (`~/.bash_history`, `~/.zsh_history`) contains commands you don't recognize? | Any hit |
| 2.4 | Recently modified executables or scripts in home, temp, or project directories you can't explain? | Any hit |

## 3. Accounts, keys, and secrets (15 min)

| # | Check | Flag if… |
|---|---|---|
| 3.1 | `~/.ssh/authorized_keys` — every key attributed to a named person? | Any unattributed key |
| 3.2 | New local accounts, or privilege changes, in the exposure window? | Any hit |
| 3.3 | Cloud/CLI tokens on this host (AWS, GCP, Azure, GitHub, npm) used from unexpected IPs or at unexpected times? (Check the providers' audit logs.) | Any hit |
| 3.4 | `.env` files, private keys, or wallet/credential files readable by the server's user account? | YES — rotation required (see verdict) |

## 4. Network traces (10 min)

| # | Check | Flag if… |
|---|---|---|
| 4.1 | Firewall / EDR / proxy logs show inbound connections to the MCP port from addresses you don't recognize? | Any hit |
| 4.2 | Outbound connections from the host to unknown destinations during the exposure window? | Any hit |
| 4.3 | DNS or proxy logs show the host fetching executables or archives from unfamiliar hosts? | Any hit |

## Verdict

- [ ] **CLEAN** — server was loopback-only or stdio-only, or no flags.
      Apply Step 4 of `REMEDIATION.md` (remove or stdio) and Step 5
      verification.
- [ ] **SUSPICIOUS** — server was network-reachable but no concrete
      compromise indicators. Rotate the credentials the account could
      read, remove the packages or move to stdio, and keep the host
      under heightened logging until every flag is explained.
- [ ] **COMPROMISED** — any unattributed process, persistence
      mechanism, key, or confirmed external connection to the MCP port.
      Stop. Incident response: preserve the host, rebuild or reimage
      as your policy requires, and rotate **all** credentials that were
      ever present on it. Updating an npm package does not remediate a
      compromised host.

Signed off by: ______________________  Date: ______________

*Sources: Pluto Security, "TARS Wars" (December 28, 2026); VulnCheck
advisory for CVE-2026-81735; Ostorlab analysis of CVE-2026-81735.*
