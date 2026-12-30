# Settings reference

## Global — Thunderbolt tab → Routing (OpenFabric / FRR)

OpenFabric is the **control plane** for multi-hop fabrics (rings, “reach C through B”, mixed Proxmox/Unraid labs). It does **not** install FRR packages — use optional companion [FabricRouting](https://github.com/ibigsnet/FabricRouting) or supply FRR yourself. Without FRR, leave OpenFabric on or off as you like; underlay static still works. UI chip **needs FRR packages** links to the Multi-hop companion card at the top of the overview.

**Skip OpenFabric / FabricRouting** for a single peer cable with static tbn IPs. Details: [routing-openfabric.md](routing-openfabric.md#when-do-i-need-this-read-this-first).

| Field | Default | Scope | Summary |
|-------|---------|-------|---------|
| Enable OpenFabric | **No** until FRR packages present | Host | Hidden until FRR; auto-on when FRR appears. Setting **No** while FRR is present is remembered (`openfabric_user_off`) |
| OpenFabric IPv6 | Yes | Host | Also run IPv6 openfabric on ifaces |
| OpenFabric area | 1 | Host | Must match peers in the same fabric |
| Router ID | auto `10.254.x.y` | Host | `/32` on `lo`, passive |
| OpenFabric NET | auto | Host | Advanced IS-IS style NET override |
| Metric reference (Mb/s) | **20000** (~20G) | Host | Auto metric ≈ ref / trained_Mbps; ≥20G floors at 1; use manual for DAC preference |

Full design, pros/cons, cost model, rings, mixed Proxmox/Unraid: [routing-openfabric.md](routing-openfabric.md) · [fabric-proxmox-unraid.md](fabric-proxmox-unraid.md).

---

## Global — Thunderbolt tab → Driver options

| Field | Default | Scope | Summary |
|-------|---------|-------|---------|
| Load modules on Apply | Yes | Host | `modprobe thunderbolt` + `thunderbolt_net` |
| E2E flow control | No (e2e=0) | **Host / whole module** | See [driver-options.md](driver-options.md) |
| Enable USB4STREAM | No | Host | Load `thunderbolt_stream` on Apply and recreate saved streams. Create/copy: **Stream** tab — [usb4stream.md](usb4stream.md) |

Not per-tbn: changing E2E affects every Thunderbolt network interface on Unraid.

---

## Peers tab — Known peers

Full detail: [peers-and-plans.md](peers-and-plans.md).

| Field / action | Summary |
|----------------|---------|
| Status | Online / offline for remembered fabric UUID |
| Path | Live `tbnN` / `thunderboltN` (may renumber) |
| Current | IPv4 on the path right now; quiet **No carrier** / **No reply** if underlay silent |
| Saved | Remembered IPv4 for this UUID; preferred on hotplug/boot |
| Remember current | Copy Current (IP/MTU/services) into Saved — optional; first **tbn Apply** already captures |
| Apply saved | Push Saved onto the path that peer currently uses; also confirms the peer for this boot (bridging / services / NAT) — [peers-and-plans.md](peers-and-plans.md#peer-confirmation-each-boot) |
| Unraid services | Per-peer listening Yes/No (remembered) |
| Apply at boot without confirmation | Per peer, default No. Yes = bridging / services / NAT return at boot without a confirm (trusts the peer’s UUID) — [peers-and-plans.md](peers-and-plans.md#peer-confirmation-each-boot) |
| Forget selected | POST + csrf. Drops the Known peers row (`peers.json`) only — not eth Interface Rules or tbn tab cfg. A still-plugged peer stays off the list until unplug. |
| Link check | Peer Unraid rate compare (shared token; on by default, polled each minute by the plugin cron, results in RAM) — [fabric-link-map.md](fabric-link-map.md) |

**First setup:** Apply on the tbn tab while linked — that fills **Saved**. Matching Current and Saved afterward is normal.

Does **not** register Thunderbolt in stock **Interface Rules** (MAC→name). Host-net MACs are unstable.

---

## Stream tab — USB4STREAM

Raw `/dev/tbstreamN` path. Not tbn IP. Details: [usb4stream.md](usb4stream.md).

| Field / action | Summary |
|----------------|---------|
| Enable (Settings) | Load module + recreate `streams.json` on Apply / boot |
| Peer path | Thunderbolt service id `domain-route.index` (e.g. `0-1.0`), not tbn0 |
| Stream name | 1–8 characters; same name on both hosts |
| in_hopid / out_hopid | **−1** = auto. Receiver first |
| Create stream | ConfigFS mkdir + hopids; save to flash |
| Tear down selected | rmdir groups; drop saved row |
| Apply saved streams | Recreate enabled rows now |
| Copy receive / send | `dd bs=256k` to/from `/dev/tbstreamN`. Files under `/mnt` or `/tmp`. Optional raw `/dev` disk (destructive) |

---

## Per-link — Thunderbolt tbnN tab

| Field | Default | Summary |
|-------|---------|---------|
| Interface description | empty | Cosmetic label in plugin config |
| MAC address | (live) | Read-only (often changes each link) |
| Enable interface | Yes | `ip link set up/down` on Apply |
| Apply (side effect) | — | Also **captures Saved** for the live remote UUID on this path (no separate Remember step) |
| Enable bonding | No (hidden unless ≥2 live Thunderbolt interfaces) | Thunderbolt-only bond when two+ `thunderbolt*`; same-peer dual-cable often one netdev — [roadmap](links-and-topology.md) |
| Bonding mode | active-backup | Prefer active-backup; 802.3ad usually fails on Thunderbolt |
| Bond name | bond-tb0 | Thunderbolt-only bond (`bond-tb0`, … — not Unraid `bond0`) |
| OpenFabric participate | **Yes** | yes / passive / no on this underlay |
| OpenFabric metric mode | auto | auto from trained rate, or manual |
| OpenFabric metric | empty | Manual integer when mode=manual |
| Enable bridging | No | Optional. Join an **existing** Unraid bridge (`br0`, `br0.N`, …). Mutually exclusive with NAT — [addressing.md](addressing.md#join-an-unraid-bridge-br0-br010-) |
| Network protocol | IPv4 only | IPv6 limited |
| Accept router advertisements (IPv6) | **No** | No = kernel `accept_ra=0` on this link, so the peer cannot add an IPv6 route or address. Yes = kernel SLAAC from the peer |
| IPv4 assignment | Static (Manual User Config) | Also: DHCP Client (Automatic); DHCP Server (Unraid-Managed). Autofill table: [addressing.md](addressing.md#autofill-by-assignment-mode) |
| IPv4 address / mask | Static seed Unraid `10.255.N.1/24` (peer `.2`) | Unique subnet per N; DHCP server mode autofills Unraid `.1` when empty or leftover historical `.2` |
| DHCP pool start / end | (derived) | Shown for DHCP Server; default `.2`–`.254` when host is `.1` (excludes Unraid’s address) |
| IPv4 default gateway | empty | Optional next hop on this link (static mode) |
| Enable default route | No | Don’t steal system default from eth0 |
| Use these settings for any device | **No** | Yes = this tab applies to every device on the link, without a per-boot confirm; Saved plans are ignored here — [peers-and-plans.md](peers-and-plans.md#any-device-on-a-link) |
| Share host uplink (NAT) | **No** | Optional. Peer reaches internet through Unraid when it has no Wi‑Fi/Ethernet of its own. Leave No for ordinary P2P. Mutually exclusive with bridging — [nat-share-uplink.md](nat-share-uplink.md) |
| NAT uplink interface | **Auto** | Shown when NAT is Yes. Auto = Unraid’s default-route iface (`br0`/`wlan0`/…) |
| Peer may reach | **Internet and LAN** | Shown when NAT is Yes. **Internet only** drops private / CGNAT / link-local destinations (DNS to Unraid’s private nameservers allowed) |
| Path line (read-only) | (derived) | Compact underlay · peer · `NAT off` or `underlay → uplink (ip) → internet` |
| Desired MTU | **1500** (default) | Leave 1500 unless you opt into jumbo. **Enable jumbo frames** + 9000 (typical) can reduce packet/CPU cost on older or weaker hosts; **both ends must match**. See [mtu-and-throughput.md](mtu-and-throughput.md) |
| Unraid services on this link (listening) | No (recommend Yes for SMB/NFS/web) | Per peer; remembered; overview table + Harden all. Does **not** start NBD — use **NBD Export** (Network Services → NBD) and bind to the Thunderbolt IP. |
| Link rate (Known peers / quality) | (live / last) | Equal RX≈TX → **N Gb/s full-duplex** (optional · N-lane). Asymmetric → **TX … (to peer) · RX … (from peer)**. |
| IPv4 (live) | (live) | Read-only from kernel |
| Bond / bridge membership | (live) | Read-only |

Full addressing discussion: [addressing.md](addressing.md).  
Peer examples: [peer-scenarios.md](peer-scenarios.md).  
Routing: [routing-openfabric.md](routing-openfabric.md).  

---

## Help in the UI

Click **Help** or a field **label** for blue `inline_help` panels (same mechanism as eth0 / Storage Guard).  
Long-form text stays in these docs; helpers link here when relevant.
