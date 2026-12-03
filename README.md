<p align="center">
  <img src="docs/assets/banner.svg" alt="macctl: a headless control center for your MacBook" width="100%">
</p>

<p align="center">
  <img alt="version 0.4.0" src="https://img.shields.io/badge/version-0.4.0-338ced?style=flat-square">
  <img alt="CLI: Python 3.10+" src="https://img.shields.io/badge/CLI-Python%203.10%2B-3776AB?style=flat-square&logo=python&logoColor=white">
  <img alt="daemon: Python 3.9, stdlib only" src="https://img.shields.io/badge/daemon-Python%203.9%20%C2%B7%20stdlib%20only-3776AB?style=flat-square&logo=python&logoColor=white">
  <img alt="target: macOS" src="https://img.shields.io/badge/target-macOS-111111?style=flat-square&logo=apple&logoColor=white">
  <br>
  <img alt="one dependency: rich" src="https://img.shields.io/badge/dependencies-rich-00a888?style=flat-square">
  <img alt="panel: vanilla ES modules, no build step" src="https://img.shields.io/badge/panel-vanilla%20JS%20%C2%B7%20no%20build%20step-e76624?style=flat-square&logo=javascript&logoColor=white">
  <img alt="152 tests" src="https://img.shields.io/badge/tests-152%20passing-0aac23?style=flat-square&logo=pytest&logoColor=white">
  <img alt="license: all rights reserved" src="https://img.shields.io/badge/license-all%20rights%20reserved-555555?style=flat-square">
</p>

<p align="center">
  <b>Run a MacBook from another computer.</b><br>
  A <code>macctl</code> CLI on your machine, and a live 17-view web panel served by a small daemon on the Mac.<br>
  Shell, screen, files, processes, network, power, Homebrew, launchd, logs, security: all of it, headless.
</p>

<p align="center">
  <a href="#quick-start">Quick start</a> ·
  <a href="#the-cli">The CLI</a> ·
  <a href="#the-web-panel">The web panel</a> ·
  <a href="#how-it-fits-together">How it fits together</a> ·
  <a href="#security-model">Security model</a> ·
  <a href="#license">License</a> ·
  <a href="https://github.com/glizzy5oblin/mac-manager/releases">Releases</a>
</p>

<p align="center">
  <img src="docs/screenshots/tour.webp" alt="A tour of the web panel: Overview, Activity, Processes, Network, Services, Debloat, Files, Security, Terminal, the command palette and the light theme" width="100%">
</p>

<p align="center"><sub>Screenshots show a fictional Mac ("demo-air") served by a demo server: the real panel, fake data.</sub></p>

---

## Highlights

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="docs/screenshots/overview.webp"><img src="docs/screenshots/overview.webp" alt="Overview"></a>
      <h3>Overview</h3>
      <p>Live tiles for CPU, memory, disk, network, battery and load, the screen lock and thermal state, and a <b>needs attention</b> list: missing grants, FileVault, full disks, failed jobs.</p>
    </td>
    <td width="50%" valign="top">
      <a href="docs/screenshots/activity.webp"><img src="docs/screenshots/activity.webp" alt="Activity"></a>
      <h3>Activity</h3>
      <p>Hours of history from a sampler on the Mac: CPU per core and as a heat map, memory pressure, network, disk, GPU and energy.</p>
    </td>
  </tr>
  <tr>
    <td valign="top">
      <a href="docs/screenshots/processes.webp"><img src="docs/screenshots/processes.webp" alt="Processes"></a>
      <h3>Processes</h3>
      <p>A list or a tree. Send signals, and open any process to see its files, sockets, children and code signature.</p>
    </td>
    <td valign="top">
      <a href="docs/screenshots/terminal.webp"><img src="docs/screenshots/terminal.webp" alt="Terminal"></a>
      <h3>Terminal</h3>
      <p>Interactive shells on real pseudo-terminals, as the user or as root, in tabs, right in the browser.</p>
    </td>
  </tr>
  <tr>
    <td valign="top">
      <a href="docs/screenshots/network.webp"><img src="docs/screenshots/network.webp" alt="Network"></a>
      <h3>Network</h3>
      <p>Interfaces, Wi-Fi, listening ports, connections, routes, DNS and proxies, diagnostics, and a history of IP, router and MAC changes.</p>
    </td>
    <td valign="top">
      <a href="docs/screenshots/services.webp"><img src="docs/screenshots/services.webp" alt="Services"></a>
      <h3>Services</h3>
      <p>Every launchd agent and daemon: status, <code>launchctl print</code>, the plist, start, stop, enable and disable.</p>
    </td>
  </tr>
  <tr>
    <td valign="top">
      <a href="docs/screenshots/files.webp"><img src="docs/screenshots/files.webp" alt="Files"></a>
      <h3>Files</h3>
      <p>Browse, preview, edit, upload, download, copy, move and trash, with Spotlight and content search, as the user or as root.</p>
    </td>
    <td valign="top">
      <a href="docs/screenshots/security.webp"><img src="docs/screenshots/security.webp" alt="Security"></a>
      <h3>Security</h3>
      <p>SIP, FileVault, Gatekeeper, the firewall and its app rules, sharing, pending updates and profiles, as one checklist.</p>
    </td>
  </tr>
</table>

## Quick start

> [!NOTE]
> The Mac needs **Remote Login** turned on (System Settings > General > Sharing), SSH key auth for your user, and Apple's `/usr/bin/python3` from the Command Line Tools (3.9 or newer). The daemons use only the standard library, so nothing else is installed on the Mac. macctl is developed against macOS 27.2 on Apple Silicon.

Install the CLI on your computer (Linux or macOS, Python 3.10+):

```sh
curl -fsSL https://github.com/glizzy5oblin/mac-manager/releases/latest/download/install.sh | sh
```

The installer uses uv or pipx if you have one, and otherwise puts the single-file `macctl.pyz` in `~/.local/bin`. It checks every download against the release's `SHA256SUMS`. To do it by hand instead, take an asset from the [latest release](https://github.com/glizzy5oblin/mac-manager/releases/latest):

| Asset | Install |
|---|---|
| `macctl-<version>-py3-none-any.whl` | `uv tool install ./macctl-<version>-py3-none-any.whl` or `pipx install ./macctl-<version>-py3-none-any.whl` |
| `macctl.pyz` (one file, rich bundled) | `install -m 755 macctl.pyz ~/.local/bin/macctl` |
| `SHA256SUMS` | `sha256sum -c SHA256SUMS --ignore-missing` |

Then point it at the Mac:

```sh
macctl config set host <mac-ip>
macctl config set user <mac-user>
macctl doctor                           # SSH, daemons, token, root access
macctl daemon install --root            # first time; needs sudo on the Mac
macctl panel --open                     # sign in to the web panel
```

After you upgrade macctl, `macctl daemon update` pushes the new version to the Mac and restarts both daemons, with no sudo needed.

## The CLI

<p align="center">
  <img src="docs/screenshots/cli-status.svg" alt="macctl doctor, macctl status and macctl net output" width="88%">
</p>

| Area | Commands |
|---|---|
| Status | `macctl status`, `macctl toolkit`, `macctl doctor` |
| Shell | `macctl shell "cmd"` (as the user), `macctl shell --root "cmd"` |
| Screen | `macctl screen [--out file.png]` |
| Files | `macctl files list\|read\|pull\|push …` |
| Processes | `macctl ps [filter] [--sort cpu\|mem\|pid] [-n N]`, `macctl kill PID [-s KILL] [--root] --yes` |
| Network | `macctl net` (info), `net private-mac on\|off [--ip IP] --yes`, `net ip IP\|dhcp [--mask M --router R] --yes`, `net dns 1.1.1.1 … \| auto --yes` |
| Power | `macctl power` (info), `power wake`, `power nosleep\|defaults --yes`, `power reboot [--wait] --yes`, `power shutdown --yes` |
| Homebrew | `macctl brew info\|outdated`, `brew upgrade [pkg…] --yes`, `brew install\|uninstall pkg… --yes` |
| Web panel | `macctl panel [--tunnel] [--open]` |
| Daemons | `macctl daemon install [--root] \| update \| status \| restart [--root] \| token [--sync\|--rotate --yes\|--show] \| logs [--root] \| uninstall [--root] --yes` |
| Config | `macctl config show`, `macctl config set host\|user\|timeout\|service VALUE` |

Global flags:

- `--host IP` overrides the configured host for one run.
- `--via auto|daemon|ssh` picks the transport. `auto` uses a daemon if one answers, and SSH otherwise.
- `--json` prints machine-readable output from status, ps, net, power, toolkit, daemon status, doctor and config show.

> [!IMPORTANT]
> Any command that changes the Mac needs `--yes`. Without it, macctl says what the command would do and stops.

<p align="center">
  <img src="docs/screenshots/cli-ps.svg" alt="macctl ps, macctl power, and macctl power reboot refusing to run without --yes" width="100%">
</p>

Changes that drop the network link (a private MAC address, a new IP, a reboot) start detached on the Mac. For network changes, macctl then finds the Mac again, at its new IP or by its hardware MAC in your ARP table. It checks the result and updates `config host`.

## The web panel

`macctl panel --open` signs you in to the panel the user daemon serves on port 8421. `macctl panel --tunnel` goes through SSH instead, so the token never crosses the LAN in cleartext.

| View | What it shows and does |
|---|---|
| Overview | Health at a glance: live tiles, the screen lock, thermal state, recent changes |
| Activity | Charts of CPU per core, memory, network, disk, GPU and energy, over the last few hours |
| Processes | List or tree; signals; open files, sockets, children and code signature per process |
| Screen | Watch and control the Mac: mouse, keyboard, scrolling, clipboard |
| Terminal | Interactive shells as the user or root, on real pseudo-terminals |
| Jobs | Background commands and network tools (ping, traceroute, dig, port check, HTTP timing, whois, speed test) |
| Files | Browse, preview, edit, upload, download, copy, move, trash; Spotlight and content search; as the user or root |
| Software | Apps (running and installed: open, quit, force quit, hide) and Homebrew (formulae, casks, updates, services, taps, search and install) in one view |
| Network | Interfaces, Wi-Fi, listening ports, connections, routes, DNS, proxies, diagnostics, and a History tab of IP, router, MAC and restart changes |
| Hardware | This Mac (chip, memory, displays, full system report, sound, maintenance) and Power (battery health, energy settings, schedule, assertions) |
| Storage | Volumes, APFS, a disk-usage explorer, snapshots and Time Machine |
| Services | launchd agents and daemons: status, `launchctl print`, plist, start, stop, enable, disable; a Debloat drawer switches off groups of macOS background jobs and restores them |
| Logs | Unified log search, a live stream, crash reports |
| Security | SIP, FileVault, Gatekeeper, firewall, sharing, updates, profiles |
| Users | Accounts, groups, sign-in history |
| Permissions | The privacy grants the daemon needs, checked with real probes, and the remote-access switches (Remote Login, Screen Sharing) |
| Settings | Theme and density, both daemons, the token, the audit log, the API |

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="docs/screenshots/palette.webp"><img src="docs/screenshots/palette.webp" alt="The command palette"></a>
      <b>Ctrl+K</b> searches views, actions, processes, services, ports and files. For what you highlight, a "who is this" line names the owning app, its signature and its launchd job. Press <b>?</b> for every keyboard shortcut.
    </td>
    <td width="50%" valign="top">
      <a href="docs/screenshots/overview-light.webp"><img src="docs/screenshots/overview-light.webp" alt="The light theme"></a>
      <b>Light, dark or automatic theme</b>, and a compact density, set in Settings. The panel is plain ES modules served by the daemon, with no build step and no framework.
    </td>
  </tr>
</table>

<details>
<summary><b>More screenshots</b>: listening ports, Debloat, sign-in</summary>
<br>

**Listening ports**: every socket with its process, user and address, from `lsof`.

<img src="docs/screenshots/network-ports.webp" alt="Network: listening ports">

**Debloat**: switch off groups of macOS background jobs (Siri, analytics, Game Center and others) in one step, and restore them later.

<img src="docs/screenshots/debloat.webp" alt="Services: the Debloat drawer">

**Sign-in**: paste the token, or let `macctl panel` open a link that signs you in.

<p align="center"><img src="docs/screenshots/login.webp" alt="The sign-in page" width="60%"></p>

</details>

Some panel features need macOS permissions for `/usr/bin/python3`, which the daemons run on. Grant them in System Settings > Privacy & Security:

- **Screen Recording**: the Screen view captures only the wallpaper and menu bar without it.
- **Accessibility**: mouse and keyboard input from the Screen view is silently dropped without it.
- **Full Disk Access**: Files cannot open ~/Desktop, ~/Documents, ~/Downloads and other protected folders without it.

The Screen and Permissions views show which of these are missing.

## How it fits together

```mermaid
flowchart LR
  subgraph you["Your computer"]
    cli["macctl CLI"]
    web["Browser"]
  end
  subgraph mac["The Mac"]
    sshd["sshd<br/>(as the user)"]
    ud["User daemon :8421<br/>LaunchAgent, GUI session<br/>screen · files · brew · status · run as user"]
    rd["Root daemon 127.0.0.1:8420<br/>LaunchDaemon<br/>run as root · network · power · kill --root"]
  end
  cli -- "SSH" --> sshd
  cli -- "HTTP + Bearer token" --> ud
  web -- "panel, token cookie" --> ud
  ud -- "loopback" --> rd
```

- **Executor** (`executor.py`) picks the route for every command:
  - Plain commands run as the user: on the user daemon, or over SSH.
  - `--root` commands go to the root daemon, either through the user daemon or directly. Without a daemon they use `sudo -n` over SSH.
  - A failed command is never retried as root, or over another route.
- **Shared actions** (`macos.py`): the CLI and the panel build the same validated commands for network, power and kill. The parsers live there too. This module and `web.py` are stdlib-only and work on Python 3.9.
- **Link-dropping changes** (private MAC, IP, reboot) are started detached on the Mac. For network changes, `macctl` then waits and finds the Mac again, either at the new IP or by its hardware MAC in your ARP table. It checks the result and updates `config host`. The Mac logs each network change to `/var/tmp/macctl-net.log`.

## Security model

- **Token.** Every daemon endpoint except `/api/health` needs the shared token.
  - It is stored on the Mac in `~/.macctl/token` and on your computer in `~/.config/macctl/token`, both mode 600.
  - It is sent as `Authorization: Bearer …`, or as an HttpOnly, SameSite=Strict cookie that the panel's sign-in page sets.
  - The daemons re-read the token file on every request, so `macctl daemon token --rotate --yes` takes effect without a restart.
  - With no token file, the API refuses everything.
- **POSTs.** Anything that changes state is a POST with a JSON body. A form on another website cannot send one, because JSON needs a CORS preflight.
- **Pages.** Pages send CSP, `X-Frame-Options: DENY` and `no-store`. The panel escapes all data it puts into the page.
- **Root daemon.** It listens on 127.0.0.1 only, set in `~/.macctl/daemon.json`, so the LAN reaches root work only through the authenticated user daemon.
- **Audit log.** Every run and action is logged with the client IP, to `~/.macctl/daemon.log` and `/var/log/macctl-daemon.log`.

> [!WARNING]
> **Known limits.**
> - **Cleartext HTTP on the LAN.** The daemons use plain HTTP, so someone sniffing your Wi-Fi can read the token. Use `macctl panel --tunnel`, which goes over SSH. The CLI falls back to SSH with `--via ssh`.
> - **The token is a root password.** Anyone who has it can open a root shell in the panel's Terminal, or edit any file through Files as root. Keep it secret, and rotate it with `macctl daemon token --rotate --yes` if it leaks.
> - **The user account is effectively root.** The root daemon runs code from the user-owned `~/.macctl/src`. That is how it gives root without a sudo password, so anyone who can write as the Mac user can become root.

## License

Copyright © 2026 glizzy5oblin. **All rights reserved.**

macctl is not open source. Its source code is not published, and no license is granted to copy, modify, redistribute or sublicense it or its releases.

<p align="center">
  <br>
  <img src="docs/assets/icon.svg" alt="" width="40"><br>
  <sub>macctl 0.4.0 · Python + rich on your computer · stdlib Python 3.9 and vanilla JS on the Mac</sub>
</p>
