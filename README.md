# per-scholas-it-helper

Study resources for the **Per Scholas IT / CompTIA A+** certification
path — study-guide materials and interactive, hands-on modules that
teach a concept by letting you build it, inspect it, and watch it work.

## How to use it

Clone the repo, then just double-click any module's `.html` file. It
opens in any browser from `file://` — no server, no build step, no
install, no internet connection needed.

```bash
git clone https://github.com/La5tella/per-scholas-it-helper.git
cd per-scholas-it-helper
# double-click: Interactive Modules/Networking/ethernet-packets.html
```

## What's here

```
Interactive Modules/
└── Networking/
    └── ethernet-packets.html   # Ethernet Packet Lab
```

### Ethernet Packet Lab — `Interactive Modules/Networking/ethernet-packets.html`

Build an Ethernet packet from scratch, then send it across the internet:

1. **Compose** — message, transport (TCP/UDP), IPs, MACs, ports.
2. **Build** — Payload → Transport → IP → Ethernet, with real RFC 1071
   Internet checksums and a real CRC-32 FCS.
3. **Inspect** — a clickable hex dump: click any byte or field to see
   what it is, which layer it belongs to, and what the value means in
   plain English.
4. **Checksums** — live worked examples for the IP header, transport,
   and FCS checksums, computed from your actual packet, with a
   flip-one-bit demo.
5. **Transit** — watch the packet hop PC → switch → ISP router →
   backbone → destination router → server (TTL decrements, MACs are
   rewritten, IPs stay the same).
6. **Quiz** — four questions with explanations.

## Rules for adding a module

- One self-contained `.html` file per module, placed in
  `Interactive Modules/<Domain>/` (e.g. `Networking/`, `Operating
  Systems/`, `Security/`).
- No external assets, no `fetch`, no build step — the file must work
  from `file://` on its own. No servers, launchers, or hosting.
- Teach by doing: build the thing step by step, let the student
  inspect every part, then simulate it in use, and end with a quiz.
- Keep the module byte-identical to the tested build you verified
  before committing it.
