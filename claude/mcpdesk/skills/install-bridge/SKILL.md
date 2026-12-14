---
name: install-bridge
description: Install and connect the MCP Desk Bridge (Docker container, IPv6 where possible) on this computer or on a computer the user names; Windows, Linux and macOS. Optionally installs Claude Code or Codex first. Use when the user asks to install, set up or connect the MCP Desk Bridge, or to get an AI client working with MCP Desk on a new computer.
---

# Install and connect the MCP Desk Bridge

The one source of truth is https://mcpdesk.ai/instruction/bridge-setup.md. This skill does not copy it: it adds only the
orchestration around it. Fetch that page at the start of every run, read it, and follow it in order.

## Act first, ask only at a human stop

**The user asking you to install, set up or connect the bridge IS the permission** for every standard step of the page:
installing Docker when it is missing, turning IPv6 on (`--enable-ipv6`), restarting Docker where the page says so, the default
workspace folder, all AI clients found. Do not ask for a yes, a plan approval or a choice. In your first reply say in one or
two lines what you are about to do, and run the first command in that same turn.

Defaults, never a question: this computer (the one your shell runs on); IPv6 on; workspace `~/MCPDeskFiles` (`--no-workspace`
only if the user said so); every AI client the installer finds; the account the user signs in with; the official installer line.

Ask, or rather hand over, only at a real human stop: the browser sign-in and **Allow**, an administrator password or UAC prompt,
a licence screen, virtualization off in BIOS, a restart, a new login session on Linux. Then say exactly what the user does, and
stop. Never end a turn with "shall I proceed?", "do you want me to...?" or a list of options on a step you can take yourself.
A step that fails: read the error, apply the page's table for that exit code, try again; report only when the page says to stop.

## Rules that never change

- Never copy, transfer or read out the user's stored tokens, API keys or auth files (MCP Desk sign-in, Claude, Codex, Docker,
  SSH, cloud) to another computer, into a file, a chat message or a command line. Another computer gets its own login.
- Logins are the user's step: the MCP Desk "Sign in and Allow" page in a browser, `claude` then `/login`, `codex login --device-auth`,
  or a key the user types themselves on that computer. Show the device URL or code the tool prints; the user completes it.
- Docker `daemon.json` or IPv6 edits and Docker restarts happen only in the cases the bridge-setup page names with its own
  `fix=` word (the Linux rootful-Docker `fix=enable-ipv6` and `fix=restart-docker` cases), and only after the user's yes. Never edit
  Docker Desktop settings or `.wslconfig`. A Mac with Docker Desktop that reports `fix=none` is a final state, not a failure.
- On the owner's own Mac the bridge runs only in a container: nothing of MCP Desk is installed natively, and no test agent is
  started there. Installing Docker Desktop is the most that is allowed.
- Run the installer as an ordinary user: no `sudo`, no elevated PowerShell. If your shell runs as root or SYSTEM (some remote
  desks do), switch to the user's own session first. On Windows run it as the interactive desk user, for example through a
  scheduled task with `/IT /RL LIMITED`; `status` run as SYSTEM sees a different Docker context and wrongly says "no bridge
  container was set up here".
- Throwaway Linux test user: give it an unused uid (`useradd -u <unused>`), and clean up only by exact PID. Never kill processes
  by pattern (`pkill -f`): it hits the user's own processes.
- The user's request is the permission (see "Act first"). Name each system change in one line as you make it (Docker install,
  IPv6 for Docker, Docker restart). Two changes stay behind a plain yes, because they are root-equivalent or edit Docker's
  own config: adding the user to the `docker` group, and editing `/etc/docker/daemon.json`; the request to install covers them
  only when the page names that exact step for this computer. Everything else needs no yes.

## 1. Which computer

- The bridge goes on the user's own computer. Route, first that works: your own local shell if it runs on that computer; then the mcpdesk `run_command` / `start_task` on the user's linked desk when that desk IS the user's own computer (their request and approval cover it: do not ask again); then computer use (open Terminal, paste the installer line); only as a last resort hand the user the line. Do not stop at instructions. Run it, wait for `mcpdesk: RESULT`, install or start Docker if missing, get the browser Allow done, verify, report.
- Never install through a desk that is another computer (a server, a production machine, someone else's).
- To set up another computer the user owns, run the commands in that computer's own shell session (for example a linked desk's
  `run_command`, as the user's account and not as SYSTEM or root), never on a production server and never on a machine the user
  did not name. Say which computer and which account you are about to change before you start.
- Detect the OS first (`uname -s`, or `$env:OS` / `Get-ComputerInfo` on Windows) and report it in one line. Server editions of
  Windows cannot run Docker Desktop: the installer stops with exit 20 or 22; report it, do not force it.

## 2. Optional: install the AI client first

Only when the user asks for it, and only as the user's account on that computer:

| OS | Claude Code | Codex |
|---|---|---|
| macOS, Linux | `curl -fsSL https://claude.ai/install.sh \| bash` | `npm install -g @openai/codex` (Node.js needed) |
| Windows | `irm https://claude.ai/install.ps1 \| iex` | `npm install -g @openai/codex` (Node.js needed) |

Check with `claude --version` and `codex --version`. The Claude Code installer does not put `~/.local/bin` (Windows:
`%USERPROFILE%\.local\bin`) on PATH: call it by full path or add that folder to the user's PATH. Then ask the user to log in on that computer (`claude` then `/login`;
`codex login --device-auth`). Do not continue to a step that needs the client until the user says the login is done.

## 3. Run the bridge-setup page

1. Fetch https://mcpdesk.ai/instruction/bridge-setup.md and read "Which computer", "What changes", "When to stop and ask".
2. Tell the user in one line what the installer changes (the page's short list) and that a browser page will open for Sign in and Allow, then run the installer line in the same turn, without waiting for a reply:
   - macOS, Linux: `curl -fsSL https://mcpdesk.ai/install.sh | sh -s -- install --enable-ipv6`
   - Windows (PowerShell): `& ([scriptblock]::Create((irm https://mcpdesk.ai/install.ps1))) install -EnableIpv6`
   Other flags only as the page says (`--workspace` / `--no-workspace`).
   First check `docker info`. If it hangs (Docker Desktop running but the engine dead, for example
   `HCS_E_HYPERV_NOT_INSTALLED` / "No virtualization available" in a VM without nested virtualization, or an ARM64 VM), stop
   after about 60 s, report that this host cannot run the bridge, and do not keep waiting.
3. Handle the exit codes exactly as the page's "Read the result" and "Step 2b" say (20, 21, 22 and 23). On Linux, exit 22 for
   socket permission means `sudo usermod -aG docker <user>` and then `sg docker -c '<installer line>'`; no new login is needed.
4. When the installer prints the sign-in address (or exits 40 because the sign-in did not finish): show the user that address in
   your reply, say "open it, sign in, press Allow, then tell me", and stop. When they say it is done, run the same installer line
   again, then Section 4. Do not ask anything else first. Other stops, when the page says to: the browser sign-in and Allow for MCP Desk, an administrator
   password, UAC, a licence screen, enabling virtualization in BIOS, a Windows restart (only when the installer asks and the
   user's yes covered it), a new login session on Linux.
   Headless or redirected runs (a remote shell, `run_command`) do not print the sign-in URL on Windows: find the login container
   with `docker ps` and read the URL from `docker logs <container>`. Hand that URL to the user to open in their own signed-in
   browser and press Allow. On a remote Linux host the callback is `127.0.0.1:6284` on that host: the user opens the URL after
   `ssh -L 6284:127.0.0.1:6284 <host>`. Never sign in for them.
5. IPv6: Linux with host networking needs no change. Only when the output has `fix=enable-ipv6` or `fix=restart-docker` (Linux,
   rootful Docker forced to bridge networking) and the user said yes to it: follow the page's own text for that case. It backs up
   `/etc/docker/daemon.json` first; `uninstall` restores the AI client files, and the `daemon.json` copy is put back by hand. For any other `fix=` word (for example `fix=rerun-host-network`, `fix=remove-network`) follow the page. Say in one line that running containers restart with Docker.

## 4. Verify and connect

Do all of this yourself, in order, right after the install succeeds. Do not ask whether to verify.

- Run the page's `status` line: it must show a healthy, signed-in bridge and `mcpdesk: IPV6 ... container=ok direct6=ready`.
  Other IPv6 words still work through the encrypted relay: report them, they are not an install failure.
- Run the page's two local probes and Step 4 (connect the AI clients), then check the client lists the entry:
  `claude mcp list` and `codex mcp list` show `mcpdesk`. Claude Code and Cursor get the stdio entry (`<engine> exec -i mcpdesk-bridge /mcpdeskagent bridge`, one desk session per window); Codex, Grok and VS Code get the HTTP entry `http://127.0.0.1:6283/mcp`. Exit 60 means a client file could not be changed: add the entry by hand as Step 4 of the page says. Make one real tool call (`list_desks`).
- If the route to a desk is not direct, say "MCP Desk Direct connection is not available on this network, the encrypted relay is
  used", in those words; do not use other names for it.

## 5. Report

One short table per computer: OS and account, AI client installed (version), login done by the user (yes/no), bridge installer
exit code, human stops (which), the IPv6 line, client entries, tool call result, and what to run to undo (`curl -fsSL https://mcpdesk.ai/install.sh | sh -s -- uninstall` /
the same call of `install.ps1` with `uninstall`; add `--purge` only to delete the sign-in too). Never include a token, key or auth file content in the report.
