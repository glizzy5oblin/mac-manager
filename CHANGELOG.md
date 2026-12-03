# Changelog

## v0.4.0 - 2026-12-03

The first public release of macctl: a CLI on your computer and a live web panel served by a small daemon on the Mac, for running a MacBook headless over SSH.

### Getting started

**On the Mac:** turn on Remote Login (System Settings > General > Sharing), set up SSH key auth for your user, and make sure Apple's `/usr/bin/python3` is there (Command Line Tools, 3.9 or newer). Nothing else is installed on the Mac.

**On your computer** (Linux or macOS, Python 3.10+):

```sh
curl -fsSL https://github.com/glizzy5oblin/mac-manager/releases/latest/download/install.sh | sh
macctl config set host <mac-ip>
macctl config set user <mac-user>
macctl doctor                  # checks SSH, daemons, token and root access
macctl daemon install --root   # first time only; asks for sudo on the Mac
macctl panel --open            # signs you in to the web panel
```

For the panel's Screen and Files views, grant `/usr/bin/python3` **Screen Recording**, **Accessibility** and **Full Disk Access** in System Settings > Privacy & Security. The Permissions view shows which are missing.

### Downloads

| File | Use it for |
|---|---|
| `install.sh` | The one-line install above. Uses uv or pipx if you have one, otherwise installs `macctl.pyz`. Checks every download against `SHA256SUMS`. |
| `macctl-0.4.0-py3-none-any.whl` | `uv tool install ./macctl-0.4.0-py3-none-any.whl` or `pipx install ./macctl-0.4.0-py3-none-any.whl` |
| `macctl.pyz` | One file with its dependency bundled: `install -m 755 macctl.pyz ~/.local/bin/macctl` |
| `SHA256SUMS` | `sha256sum -c SHA256SUMS --ignore-missing` |

### New since 0.3.0

**Added**

- **Permissions** view and an Overview "Needs attention" list (`attention.py`): missing macOS grants, SIP, FileVault, Gatekeeper, firewall, full disks, low battery, throttling, failed launchd jobs. Remote Login can be switched from the panel (`sys.remotelogin`).
- **Network History** tab (`events.py`): the daemon records changes of interface, IP, router and MAC, Mac restarts and daemon starts every 20 s into `~/.macctl/events.jsonl` (`GET /api/events`).
- **Command palette search**: processes, services, listening ports and files, plus a "who is this" line (`who.py`, `GET /api/who`, `GET /api/search/files`).
- **Services > Debloat** (`debloat.py`, `svc.debloat`, `svc.debloat_system`): groups of macOS background jobs that can be disabled and restored. With SIP on, running Apple jobs cannot be stopped, so a disable applies at the next login or restart (the result says so). Protected jobs (SSH, macctl, screen sharing, Wi-Fi, Bluetooth, audio, login) are rejected on the server.

**Changed**

- Navigation regrouped (Monitor, Control, Data, Machine, Security & access, Internals, Panel). Apps and Homebrew are now **Software**; Power and System info are now **Hardware**. The old `#/apps`, `#/brew`, `#/power` and `#/system` links and the `g b`, `g w`, `g i` shortcuts still work.

**Fixed**

- The panel told you to grant privacy permissions to the Python.app; macOS checks `/usr/bin/python3` (`remote.tcc_app`).

## v0.3.0 - 2026-12-02

### Added

The web panel is rebuilt as a set of ES modules (`static/js/`, one file per view), with 18 views:

- **Overview**: health at a glance. Live tiles with sparklines for CPU, memory pressure, battery and more, plus the screen lock, thermal state, and what changed since the daemon started.
- **Activity**: charts of CPU (per core), memory and pressure, network, disk, GPU and energy, from a sampler in the daemon (`sampler.py`). It samples every 2 s while someone is watching and keeps the last few hours.
- **Processes**: list and tree, filters (mine, apps, root, other users, active), and signals. Each process has info, open files, network, children and code-signature tabs.
- **Screen**: see and control the Mac: mouse, keyboard, scrolling and the clipboard (`remote.py`). It shows which macOS permissions are missing and can ask macOS for them.
- **Terminal**: interactive shells, as the user or as root, on real pseudo-terminals, with an xterm-compatible emulator (`term.js`). Full-screen programs such as top, vim and less work.
- **Jobs**: background commands and network tools (ping, traceroute, dig, port check, HTTP timing and headers, whois, route to host, speed test), with live output (`jobs.py`).
- **Files**: browse, preview, edit, upload (drag and drop), download (zip for folders), copy, move, trash and delete, as the user or as root. Also Quick Look thumbnails (three at a time, so the panel's own requests are not stuck behind them; a file with no preview is remembered for 10 minutes), name, Spotlight and content search, and pinned and recent folders (`fileops.py`).
- **Apps**: running and installed applications, with quit, force quit, hide, open, and show in Files.
- **Homebrew**: installed formulae and casks, updates, services and taps, search and install. Long operations stream their output.
- **Network**: overview, interfaces, Wi-Fi, listening ports, connections, routes and neighbours, DNS and proxies, and diagnostics.
- **Power**: battery health, energy settings, the wake and power schedule, sleep and wake history, and power assertions.
- **Storage**: volumes, disks and APFS containers, a disk-usage explorer ("What takes space"), and snapshots and Time Machine.
- **Services**: launchd agents and daemons, with filters for third-party, running, failed and disabled. Each one shows its summary, `launchctl print` output and plist, and can be started, stopped, enabled or disabled.
- **Logs**: unified log search, a live stream, and crash reports.
- **Security**: a checklist (SIP, FileVault, Gatekeeper, firewall and more), firewall, sharing and sign-in, software updates, and profiles and admin accounts.
- **Users**: accounts, groups and sign-in history.
- **System info**: About this Mac, a full system report, sound and speech, notifications, and maintenance tasks.
- **Settings**: panel options (theme, density), both daemons, the access token, the audit log, the list of actions and API routes, and an about page.

Across the panel:

- A command palette (Ctrl+K), `g` shortcuts to move between views, and `?` for the list of shortcuts.
- Light, dark and automatic themes, and a compact density.
- Sortable, filterable tables. Columns can be hidden, and the choice and sort order are remembered.
- Header pills for CPU, memory, battery and network. They hide one by one as the window narrows.
- Every view shows which data needs the root daemon, and works without it where it can. When the root daemon stops or starts answering, a toast says so and offers to refresh the view.
- Narrow windows work. Below 900 px the sidebar becomes an icon rail and the Files places list moves into a menu. Below 760 px card grids stack into one column. Wide tables scroll sideways instead of squeezing their columns.

New daemon API: about 70 routes, including `/api/live`, `/api/metrics`, `/api/procs/detail`, `/api/launchd/*`, `/api/net/detail`, `/api/wifi`, `/api/ports`, `/api/connections`, `/api/security`, `/api/storage/du`, `/api/logs`, `/api/crashes`, `/api/brew/*`, `/api/jobs/*`, `/api/files/*`, `/api/remote/*` and `/api/clipboard`. `/api/routes` lists them all.

### Tests

- 133 tests, up from 108. New ones cover the sysinfo parsers, file operations, the remote-control helpers and the new API routes. The Mac-side modules are tested on Python 3.9 as well.

## v0.2.0 - 2026-12-02

### Security

- **The daemons now need a token.** In 0.1, `GET /api/run?cmd=…` on port 8420 ran any command as root, with no authentication, for anyone on the LAN.
  - Every endpoint now needs the shared token except `/api/health` and the sign-in page.
  - The API fails closed: with no token configured, it refuses everything.
- **State changes are JSON POSTs.** GET requests no longer change anything, and POST bodies must be JSON, which blocks cross-site form attacks.
- **Strict routing.** Unknown paths return 404.
- **The root daemon listens on 127.0.0.1 only.** Root work from the LAN goes through the authenticated user daemon.
- **The CLI no longer runs commands as root on its own.** 0.1 retried failed commands as root. When only the root daemon answered, 0.1 ran every command as root.
  - Root is now used only for `--root` and for actions that need it (network, power, kill as root).
- **Escaped panel output.** The web panel escaped nothing: file names and process names went into the page raw, which allowed XSS.
- **Quoted file paths.** `macctl files` paths are quoted for the shell.
- **Security headers.** All pages send CSP, X-Frame-Options and no-store.
- **Audit log.** Commands and actions are logged with the client address.

### Added

- `macctl net`: shows the network settings and changes them.
  - Private (randomized) Wi-Fi address on or off.
  - Fixed IP or DHCP, and DNS servers.
  - After a change it waits for the Mac to come back and finds it again. It updates `config host` when the address changes.
- `macctl power`: shows sleep settings. It can wake the display, turn sleep off or back to the defaults, and reboot (with `--wait`) or shut down.
- `macctl ps` and `macctl kill`.
- `macctl panel`: prints a sign-in link for the panel. `--tunnel` goes over SSH, and `--open` opens a browser.
- `macctl doctor`: checks the connection end to end.
- `macctl config show|set`.
- New `macctl daemon` actions:
  - `update`: pushes the code and token and restarts both daemons, with no sudo needed.
  - `token`: shows the token, syncs it, or rotates it.
  - Also `logs` and `uninstall`.
- `--json` output, `--via auto|daemon|ssh` and `--host` work with every command.
- New web panel: a sign-in page and these tabs:
  - Overview, with structured metrics.
  - Processes, with kill.
  - Files, with downloads.
  - Terminal, with an as-root toggle.
  - Network, Power and Homebrew.
- The daemons stream file downloads and start detached commands in their own session.
- Test suite: 108 tests covering:
  - parsers and actions
  - the HTTP API (auth, routing, proxying)
  - executor routing
  - config
  - the CLI's `--yes` gating
- The daemon side is tested on Python 3.9 as well.

### Changed

- Every command that changes the Mac needs `--yes`, `brew upgrade` included.
- `daemon install` swaps the package in as one step, writes the token, and sets the bind addresses in `~/.macctl/daemon.json`.

## v0.1.0

- First version: status, shell, screen, files, brew, toolkit, and the user and root daemons with an unauthenticated web panel.
