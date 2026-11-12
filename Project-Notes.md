# Project notes

The repository's [`docs/`](https://github.com/Levitate0/Renzo-Hub/blob/main/docs) folder holds the parity ledger, the
parity-gap audit and a set of notes written while the Hub was being built.
Many of those notes were **handoffs** between work sessions on the client and
the servers: they record what was true and what was planned on the date they
were written, and are kept unchanged as history. Where a historical note and
this wiki disagree, the wiki and the code are right.

## Current reference

| Document | What it is |
|---|---|
| [UI_PARITY.md](https://github.com/Levitate0/Renzo-Hub/blob/main/docs/UI_PARITY.md) | The web → Compose transliteration rule, the screen-to-web-component map, and porting gotchas. |
| [PARITY-GAPS.md](https://github.com/Levitate0/Renzo-Hub/blob/main/docs/PARITY-GAPS.md) | Audit of gaps between Shiori web, Renzo web and the Hub (first generated 2026-08-21), each with evidence and a fix; closed items are marked DONE. Ends with the register of deliberate differences that must not be "fixed". |
| [PARITY-GAPS.pdf](https://github.com/Levitate0/Renzo-Hub/blob/main/docs/PARITY-GAPS.pdf) | PDF rendering of the above. It may lag the Markdown file; the `.md` is authoritative. |
| [DEMO-BUILD.md](https://github.com/Levitate0/Renzo-Hub/blob/main/docs/DEMO-BUILD.md) | The `demo` Android build used for store-listing screenshots: what it replaces, launch extras, emulator profiles. |
| [brand/](https://github.com/Levitate0/Renzo-Hub/blob/main/docs/brand) | Source artwork: banner, wordmark and icon. |
| [tools/README-CAPTURE.md](https://github.com/Levitate0/Renzo-Hub/blob/main/tools/README-CAPTURE.md) | (outside `docs/`) The screenshot-capture scripts and their current limitation. |

## Historical design notes and handoffs

Kept for context. They often name trees, paths and apps that no longer exist —
in particular the standalone Renzo and Renzo Shiori clients, removed on
2026-10-09.

| Document | Date | What it was |
|---|---|---|
| [OFFLINE-DESIGN.md](https://github.com/Levitate0/Renzo-Hub/blob/main/docs/OFFLINE-DESIGN.md) | 2026-08 | Design for the shared offline download system. The system was built from it; [Architecture](Architecture#offline-downloads) describes it as it is now. |
| [HANDOFF_renzo-hub_desktop-exe.md](https://github.com/Levitate0/Renzo-Hub/blob/main/docs/HANDOFF_renzo-hub_desktop-exe.md) | 2026-08-14 | Plan for the Windows desktop build: Kotlin Multiplatform split, offline store, packaging. Done; see [Architecture](Architecture) and [Building](Building). |
| [RENZO-SERVER-HANDOFF.md](https://github.com/Levitate0/Renzo-Hub/blob/main/docs/RENZO-SERVER-HANDOFF.md) | 2026-08-03 | Server changes the Renzo half needed for downloads and debrid streaming. |
| [RENZO-HUB-HANDOFF-2.md](https://github.com/Levitate0/Renzo-Hub/blob/main/docs/RENZO-HUB-HANDOFF-2.md) | 2026-08-03 | Second round with the Renzo server: what the Hub actioned, and server-owned resume position. |
| [TV-PAIRING-RENZO.md](https://github.com/Levitate0/Renzo-Hub/blob/main/docs/TV-PAIRING-RENZO.md) | 2026-08-04 | Server spec for sign-in by code on Renzo. The protocol is the one the Hub uses (see [Architecture](Architecture#tv-pairing)). |
| [TV-PAIRING-SHIORI.md](https://github.com/Levitate0/Renzo-Hub/blob/main/docs/TV-PAIRING-SHIORI.md) | 2026-08-04 | The same spec for Renzo Shiori: what differs on the .NET server. |
| [SHIORI-TV-COMPAT.md](https://github.com/Levitate0/Renzo-Hub/blob/main/docs/SHIORI-TV-COMPAT.md) | 2026-08-04 | Spec for making the manga half usable with a D-pad, written for the old standalone client. |
| [SHIORI-TV-COMPAT-REPLY.md](https://github.com/Levitate0/Renzo-Hub/blob/main/docs/SHIORI-TV-COMPAT-REPLY.md) | 2026-08-04 | The reply: what was built and what the port to the Hub needed. |
| [TV-NATIVE-DECOMMISSION.md](https://github.com/Levitate0/Renzo-Hub/blob/main/docs/TV-NATIVE-DECOMMISSION.md) | 2026-08-04 | Plan for retiring the standalone Renzo Android client in favour of the Hub. Completed; that client has since been removed. |
| [SHIORI-SERIES-LINKING-BUG.md](https://github.com/Levitate0/Renzo-Hub/blob/main/docs/SHIORI-SERIES-LINKING-BUG.md) | 2026-08-10 | Bug report to the Shiori server: unrelated series being merged when adding one. A server issue, not a client one. |
