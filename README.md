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
    ├── ethernet-packets.html   # Ethernet Packet Lab
    └── subnet-routing.html     # Subnet Routing Lab 2.0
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

### Subnet Routing Lab 2.0 — `Interactive Modules/Networking/subnet-routing.html`

1. **Bit Borrower** — slide the prefix and watch bits move from host to
   network/borrowed in a 32-bit strip; subnet cards (network, broadcast,
   usable range, wildcard) update live, plus a host-address validator.
   Presets: /24→/26, /16→/20, /22→/24, /24→/30.
2. **Routing Console** — editable tables for R1 and R2: change next hops,
   delete routes, or add new ones. R2 starts with no default route.
3. **Packet Theatre** — step or auto-play a packet from Host A, B, or C
   along the actual SVG links, with a live header card and a per-hop
   explainer listing every matching route (longest prefix wins). Covers
   same-subnet delivery, gateway use, TTL decrement, and drops on
   missing routes or TTL expiry.
4. **Inspect a subnet** — click a subnet card for the binary split,
   mask/wildcard, broadcast, usable range, and a live address test.
5. **Quiz** — six questions with instant feedback and explanations.

Four missions: deliver A→C, deliver C→A, reach the Internet by adding
R2's default route, and prove TTL 2 drops while TTL 3 delivers.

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
