# Forgeyn Co-work

**The unified AI coworker application for Windows + macOS, by [Forgeyn Technologies](https://forgeyn.com).**

One application — an AI coworker workspace (conversations, agents, Spaces & Pages, approvals)
with a Siri-like floating assistant, configurable wake word, voice input and spoken responses,
E2B cloud agent execution, and an AI-powered parametric CAD capability
(build123d + OpenCASCADE + OCP Viewer).

## Downloads

Get the latest signed installers from [Releases](https://github.com/Fuhad-Lab/forgeyn-cowork-releases/releases):

| Platform | Installer |
|---|---|
| Windows (x64) | `Forgeyn.Co-work_<version>_x64-setup.exe` (NSIS, recommended) or `Forgeyn.Co-work_<version>_x64_en-US.msi` |
| macOS (Apple Silicon) | `Forgeyn.Co-work_<version>_aarch64.dmg` |

Every release artifact is **minisign-signed**; the shipped application pins the release public
key and verifies every update signature before install. No unsigned artifact is ever released.

## Over-the-air updates

- Update channel: <https://releases.forgeyn.com/cowork/latest.json>
- Updates are downloaded and verified against the pinned key; a failed update changes nothing
  (the running build stays installed).
- Windows install mode: `passive` — a progress bar, no interaction required.

## How builds are made here

Desktop builds are produced by GitHub Actions **in this repository** (Windows + macOS matrix),
pulling the (proprietary) application source from the private `Fuhad-Lab/forgeyn-cowork`
repository at the release ref. The **web gate must be green before any desktop compilation**
(typecheck, lint, Playwright browser tests on the same commit) — the build never bypasses it.

This repository intentionally contains **only this README and the release artifacts** — no
application source code.

## Security & privacy

- Network law: the app talks to Forgeyn edge carriers only; the Forgeyn backend is the sole
  holder of service credentials. Provider API keys never ship inside the app.
- Assistant identity (name, wake word, what it calls you) is user-configured and stored per
  account — never hardcoded.
- The bundled runtime ships the full Python intelligence service; users never install
  Python, packages, or run terminals.

---

© Forgeyn Technologies. "Forgeyn Co-work", the ForgeMark and the Forge identity are the
property of Forgeyn Technologies. The application source is proprietary; this repository
carries only the product README and the signed release artifacts.
