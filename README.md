<div align="center">

<img src="assets/logo/opcon-kelime.svg" alt="OPCON" height="52">

**Every coding agent you run, in one quiet room.**

A native Windows and macOS console for terminal coding agents: four panes, roles,
searchable history, and a phone hand-off. Bring your own key — it is encrypted on your
device and never sent to us.

[**Download**](https://github.com/yusufgunay-esq/opcon-site/releases/latest) ·
[Website](https://yusufgunay-esq.github.io/opcon-site/) ·
[Türkçe](https://yusufgunay-esq.github.io/opcon-site/tr/) ·
[Price](#price)

<img src="assets/screens/workspace.png" alt="OPCON with four agent sessions in a quad layout and the field report panel on the right" width="100%">

*Four agents in one quad layout; the right panel is the field report.*

</div>

## What it is

Not a chat window. A command room: every agent gets a pane, a role, and a state you can read at a glance.

| | |
|---|---|
| **See all of them** | One, two or four panes, each a real terminal with its own session. The active pane paints live; the others batch output so four agents do not cost four times the CPU. |
| **Know who is waiting** | An agent that stops to ask something raises **Needs you** and a marker on its tab. You answer the blocked one instead of polling the other three. |
| **Leave the desk** | The same console opens on your phone over your own network, with the same panes. |
| **Roles set permissions** | Architect plans and never writes. Agent writes. Audit reads only. Control issues the mission orders. |
| **Search what was said** | Every session is indexed on the machine — by project, by model, by what changed. |
| **Quiet by nature** | Native Rust + Tauri, not a browser tab on top of a browser. It goes quiet when minimised and comes back with your tabs. |

**The role sets the permission, not your mood.** Four seats: *Operator* (reads, writes, runs, tests), *Chief* (plans, issues the mission orders), *Architect* (designs the structure), and *Audit* (read-only — Edit, Write and Bash are blocked by policy).

## Price

**Seven days, the whole product, free.** After that a licence is **$39 once** (Türkiye ₺549) —
one licence per person, every computer you use, updates included, offline key, no account.

The trial never locks your work or your history: when the seven days end the app asks for a key, and nothing you made is taken away.

## Download

- **Windows 10 and 11** — [installer and portable zip](https://github.com/yusufgunay-esq/opcon-site/releases/latest)
- **macOS** — follows, after its own signing

The current Windows build is **not code-signed yet**, so Windows says "unknown publisher":
choose *More info*, then *Run anyway*. The signed build replaces it as soon as the certificate
is in place.

## Privacy

OPCON runs on your computer. API keys are stored encrypted with the operating system's own
store (DPAPI on Windows, Keychain on macOS) and are never sent to the author. Histories,
projects and settings stay on your device. There is no account, no telemetry, and the only
network traffic is to the model provider you choose.

## Licence

Proprietary, © 2026 Yusuf Günay. The application's source code is not published; use is
licensed under the End User Licence Agreement that ships with it. "OPCON" and the OPCON mark
belong to Yusuf Günay and are not licensed for other products.

## This repository

Holds the website and the installers only — no application source. Site source: `index.html`,
`tr/`, `assets/`. Built as plain HTML and CSS; no framework, no build step.

© 2026 Yusuf Günay · Günay Studio · yusufgunay@gmail.com
