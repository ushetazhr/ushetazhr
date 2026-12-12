# ushetazhr

**Systems & AI Agent Engineering (Rust / MCP) · Cybersecurity & Network Auditing · Interactive Web Engineering · 3D Procedural Scripting**

I build robust, observable systems: native Rust services behind MCP, browser automation over CDP, a strict electrical linter for circuit design, and interactive 3D/web experiences. Security-minded by default — no secrets in logs, no personal data in public artifacts.

---

## Featured Work

### `tinkercad-circuits-mcp` — [ushetazhr/tinkercad-circuits-mcp](https://github.com/ushetazhr/tinkercad-circuits-mcp)

![Release](https://img.shields.io/github/v/release/ushetazhr/tinkercad-circuits-mcp?label=release&color=blue)
![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)
![Language](https://img.shields.io/badge/language-Rust-orange)

A production Rust MCP server (~1.97 MB binary) that drives **Tinkercad Circuits** through Chrome DevTools Protocol:

- **7 tools** — `tk_session_attach`, `tk_circuit_inspect_canvas`, `tk_circuit_read_netlist`, `tk_circuit_audit_electrical`, `tk_circuit_auto_wire`, `tk_circuit_spawn_and_set`, `tk_circuit_code_and_sim`
- **A\* orthogonal auto-wiring** with dwell-based CDP click simulation and post-wire verification
- **Ohm's Law electrical linter** — short-circuit, floating-pin and over-current checks from the live netlist
- **CDP browser automation** — dedicated Chrome profile, `cel.setCode` injection, Serial-evidence simulation checks
- **103 automated tests** (89 unit + 3 schema + 10 integration + 1 watermark/ownership), clippy `-D warnings` clean, stdio JSON-RPC pure (logging on stderr only)
- Ownership watermark: `tk-mcp by ushetazhr` on startup stderr · MIT · `SHA256SUMS.txt` checksummed release assets

---

## Tech Stack & Tooling

| Domain | Stack |
|---|---|
| **Systems & AI Agents** | Rust (rmcp, tokio, tungstenite), Model Context Protocol, CDP/WebSocket, Python automation |
| **Interactive Web** | TypeScript/JavaScript, Three.js, GSAP, canvas/WebGL, rich TUIs |
| **Cybersecurity & Networks** | Linux / Kali, Burp Suite, MikroTik, OSINT & auditing workflows |
| **3D Procedural** | Blender `bpy`, procedural modeling, game-ready asset pipelines |
| **Scripting & Ops** | Lua (Roblox Luau), Bash, PowerShell, GitHub CLI, Docker |

---

## GitHub Stats

<div align="left">
  <img height="160" src="https://github-readme-stats.vercel.app/api?username=ushetazhr&show_icons=true&theme=dark&hide_border=true&include_all_commits=true&count_private=true" alt="ushetazhr GitHub stats" />
  <img height="160" src="https://github-readme-stats.vercel.app/api/top-langs/?username=ushetazhr&layout=compact&theme=dark&hide_border=true&langs_count=6" alt="ushetazhr top languages" />
</div>

---

## Focus

- Reliable agent tooling: deterministic systems, evidence-based verification, clean gates
- Secure defaults: token-free logs, sanitized public artifacts, stdlib-first where it fits
- Craft: high-contrast minimal UI, motion with purpose, docs that match the code
