# Mitigation Runbook — CVE-2026-81735 (UI-TARS MCP Servers)

**Order matters.** Do these five steps in sequence. Updating the package
first tells you nothing about whether the host was already used.

Applies to: any host that installed or ran `mcp-http-server`,
`@agent-infra/mcp-server-commands`, `@agent-infra/mcp-server-filesystem`,
or `@agent-infra/mcp-server-browser` — developer workstations, build
hosts, shared dev servers.

---

## Step 1 — CLOSE: stop the exposure now

- [ ] **Stop every running instance** of these MCP servers.
- [ ] Find listeners you may have forgotten. On Linux/macOS:
      `ss -tlnp` (or `netstat -anv`) and look for node processes bound
      to `*`, `[::]`, or `0.0.0.0` on any port. `127.0.0.1` / `[::1]`
      is loopback; anything else is network-reachable.
- [ ] Until you finish this runbook, block the server's port at the
      host firewall or upstream network for everything except
      localhost.
- [ ] Check for copies started by other tools: editor/IDE MCP
      configurations, `npx` invocations in project scripts, PM2 /
      systemd / launchd entries, and teammates' shells on shared hosts.

> A server bound to a non-loopback address with these packages is an
> unauthenticated remote shell. Treat "was it reachable?" as the
> question that decides how hard the rest of this runbook bites.

## Step 2 — COPY: preserve evidence BEFORE you change anything

- [ ] Record installed package versions:
      `npm ls -g --depth=0` and the project's `package.json` /
      `package-lock.json`; also check the `npx` cache
      (`~/.npm/_npx`) — `npx` runs leave copies there.
- [ ] Save the process list, listening sockets, and the server's
      command line (including `--host` / `--port` values).
- [ ] Preserve shell history, relevant application logs, and any MCP
      client configuration files that reference these servers.
- [ ] Store copies off the host. This is your baseline for Step 5.

## Step 3 — HUNT: assume exposure means compromise until cleared

Work the checklist in `hunt-checklist.md`. In summary:

- [ ] Any period where a server listened on a non-loopback interface
      counts as exposure. Exploitation attempts against this CVE were
      recorded in the wild from December 26, 2026 (VulnCheck), and the
      vulnerable default shipped for ~18 months before that.
- [ ] Look for processes, cron jobs, systemd units, or startup items
      you don't recognize — the command server executes as the user,
      so persistence would be planted as that user.
- [ ] Review new or changed SSH keys, accounts, and tokens on the host.
- [ ] **Rotate the credentials the server's user account could read**
      (SSH keys, cloud tokens, `.env` files, browser-stored secrets) if
      the server was network-reachable. This is the guidance in the
      public analyses of this CVE, and it is the right call: a shell as
      your user could read all of it.

**If you find signs of compromise:** stop treating this as a package
update. Preserve the host state and engage your incident-response
process.

## Step 4 — MITIGATE: remove, go stdio, or lock down — in that order

Pick the highest option on this list you can live with.

1. **Remove the packages (best).** The project is archived and
   unmaintained; the servers are deprecated on npm.
   ```
   npm uninstall @agent-infra/mcp-server-commands @agent-infra/mcp-server-filesystem @agent-infra/mcp-server-browser mcp-http-server
   ```
   Also remove them from project dependencies and MCP client configs so
   they are not reinstalled.
2. **Run over stdio only.** Configure your MCP client to launch the
   server as a subprocess over stdio, with **no `--port` and no
   `--host`**. No listening socket, no network exposure.
3. **If HTTP mode is truly unavoidable:**
   - Update to `mcp-http-server` 1.2.5 / servers 1.2.30 **and** pass
     `--host 127.0.0.1` explicitly — never rely on a default.
   - Put an **authenticating reverse proxy** in front of it. The
     servers themselves have no login at any version.
   - Restrict the port at the firewall to named administrators only.
   - **Residual risk you cannot remove:** the DNS-rebinding flaw
     (GHSA-h392-jwjc-v348) is unpatched in every version, and a
     loopback bind does not stop it. A user on the host who browses a
     malicious page can still be used as a bridge to the server.
     For this reason GhostCorp does not consider HTTP mode — even
     loopback-bound — a safe steady state for these packages.

## Step 5 — VERIFY: prove nothing is listening and nothing was left behind

- [ ] Re-run the socket check from Step 1: no process from these
      packages is bound to a non-loopback address (or listening at
      all, if you chose stdio/removal).
- [ ] Confirm installed versions (if any remain) are 1.2.5 / 1.2.30 or
      later, and that MCP client configs contain no `--port` HTTP
      entries pointing at old installs.
- [ ] Confirm every flag from the hunt checklist is explained or
      escalated.
- [ ] Confirm credential rotation (Step 3) is complete for any host
      that was exposed.
- [ ] Search the estate for other installs: these packages spread via
      tutorials and `npx` one-liners. Check CI runners and shared dev
      boxes, not just laptops.
- [ ] Document: hosts checked, exposure windows, versions found,
      actions taken, hunt outcome.

---

## Quick reference

| Item | Value |
|---|---|
| CVE | CVE-2026-81735 (CVSS 10.0, CWE-306) |
| Related unpatched flaw | GHSA-h392-jwjc-v348 — DNS rebinding to command execution (9.6, per Pluto Security); no fix in any version |
| Vendor advisory | **None published by ByteDance** |
| Exploitation | VulnCheck KEV, added Dec 26, 2026 (canary-detected attempts); not in CISA KEV as of Dec 30, 2026 |
| Source fix | Commit `c2ad42e3` (Jul 1, 2026) — bind default only |
| npm status | 1.2.5 / 1.2.30 (Dec 30, 2026) carry the bind fix; all affected packages deprecated with a CVE warning |
| Repository | github.com/bytedance/UI-TARS-desktop — **archived Nov 9, 2026**, unmaintained |
| Safe end states | Packages removed, or stdio transport only |
