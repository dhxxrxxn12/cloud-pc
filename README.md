# ☁️ cloud-pc

[![Status](https://img.shields.io/badge/status-planned-yellow)](#status)

A planned **personal cloud PC**: a remote desktop/compute environment you can
reach from anywhere — your own always-on machine, accessible from phone,
tablet or browser.

> **Status: placeholder / roadmap.** This repository currently contains only
> this document. No code has shipped yet — this README is the design brief
> the implementation will follow.

## Vision

- **Anywhere access** — connect from a phone or browser to a persistent
  desktop session (streaming display, keyboard/mouse, clipboard sync)
- **Always on** — runs headless on a home server/Mac/mini-PC, wakes on
  connection, survives reboots with sessions intact
- **Local-first privacy** — your files and session stay on your hardware;
  remote access goes through your own tunnel/VPN (e.g. Tailscale), never a
  third-party cloud desktop subscription
- **Assistant-ready** — designed to pair with a local AI agent (see
  [NOVA](https://github.com/dhxxrxxn12/nova) / Rose) that can drive the
  desktop, run jobs and report back

## Planned architecture

| Layer | Plan |
|---|---|
| Host | Headless macOS/Linux box running a persistent user session |
| Streaming | WebRTC-based remote display (low latency, phone-friendly) |
| Access | Tailscale/WireGuard overlay — no public exposure by default |
| Session | Reconnectable desktop session, clipboard/file transfer |
| Wake-on-connect | On-demand wake from sleep over LAN/WoL where supported |

## Roadmap

- [ ] Spike: headless session + WebRTC stream to a browser client
- [ ] Phone client (touch/keyboard, clipboard sync)
- [ ] Wake-on-connect + auto-lock policies
- [ ] Agent integration (drive the desktop via accessibility/automation)
- [ ] Packaging: one-command install for macOS and Linux hosts

## Why a separate repo?

`cloud-pc` is the *environment*; the AI assistants (NOVA, Rose) are the
*operators*. Keeping them separate lets the desktop substrate evolve
independently of any single assistant.

---

**Author:** [dhxxrxxn12](https://github.com/dhxxrxxn12)
**License:** not yet specified — all rights reserved by default.
