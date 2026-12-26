# OT/ICS Cybersecurity Labs (Cisco Packet Tracer 9.2.0)

Hands-on **Operational Technology (OT)** and **Industrial Control Systems (ICS)** security labs built and verified in **Cisco Packet Tracer 9.2.0 (December 2026 release)**. This repository documents live multi-protocol telemetry collection across factory and power-grid protocols, followed by a full security audit, routing/NAT debugging workflow, and least-privilege hardening of a **Cisco ISA-3000-2C2F** industrial firewall.

> **Repository Hygiene & OPSEC Notice:** All `.pkt` and `.pka` project binaries are excluded via `.gitignore` and kept strictly local. Screenshots were inspected for sensitive data, excluding unmasked credentials, temporary mount paths, and local user identifiers. Every PNG in `assets/` was losslessly stripped of non-essential metadata chunks (`tEXt`, `zTXt`, `iTXt`, `eXIf`, `pHYs`, `tIME`) with zero pixel recompression.

---

## Lab Index

| Lab | Title | Platform / Protocols | Key Engineering Outcomes |
| :--- | :--- | :--- | :--- |
| **[Lab 01](docs/lab01-data-historian.md)** | Data Historian & 6-Protocol OT Telemetry | `IE-9320`, `PLC_Collector`, `Data Historian0`, `Supervisory Workstation`, CIP, Modbus TCP (`502`), OPC-UA, IEC 61850 GOOSE / SV / MMS (`102`) | Ordered startup of 10-device hub topology; live dashboard displaying 6 simultaneous OT/ICS protocol charts; documented UI refresh workflow. |
| **[Lab 02](docs/lab02-isa3000-dmz-hardening.md)** | ISA-3000 Industrial Firewall Audit, Debugging & Hardening | `ISA-3000-2C2F`, ASA `9.16(2)3`, Static 1-to-1 NAT, ACLs, Static Routing | Remediated 4 wide-open `permit ip any any` ACLs and off-subnet return routes; caught automatic `access-group` unbinding; verified PT 9.2.0 pre-NAT ACL matching via `hitcnt`; saved hardened policy (`2134 bytes [OK]`). |

---

## Executive Summaries

### Lab 01: Data Historian & 6-Protocol OT Telemetry
A 10-device `IE-9320` industrial hub aggregates telemetry from factory automation (**CIP**, **Modbus TCP/502**, **OPC-UA**) and digital substation (**IEC 61850 GOOSE**, **SV**, **MMS/102**) nodes through `PLC_Collector` into `Data Historian0`. The `Supervisory Workstation` renders real-time time-series charts for all 6 protocols simultaneously, demonstrating why OT architectures buffer plant data behind a historian rather than exposing field controllers directly to corporate IT queries.

Full write-up and all 7 proof screenshots: [`docs/lab01-data-historian.md`](docs/lab01-data-historian.md)

![6-Protocol Live OT Telemetry Dashboard](assets/data-historian/ot-historian-6-protocol-hero.png)

### Lab 02: ISA-3000 Industrial Firewall Audit, Debugging & Hardening
An `ISA-3000-2C2F` (ASA `9.16(2)3`) enforces perimeter and zone isolation across `outside1` (IT, security-level `0`), `inside1` (DMZ, security-level `50`), and `inside2` (OT, security-level `100`), with 5 static 1-to-1 NAT mappings (`172.30.0.x` <-> `10.105.30.x`). The audit uncovered and remediated:

1. **Wide-Open Baseline ACLs:** All 4 inbound ACLs (`outside1_access_in`, `inside1_access_in`, `outside2_access_in`, `inside2_access_in`) shipped as `extended permit ip any any`.
2. **Off-Subnet Return Routes:** Static routes for `11.105.30.0/24` and `13.105.30.0/24` pointed to `11.105.30.1` instead of upstream router `12.105.30.1`.
3. **Automatic `access-group` Unbinding:** Deleting the last ACE from `outside1_access_in` automatically removed the interface binding, resetting rule hits to `hitcnt=0` and restoring default lower-to-higher drops until explicitly rebound.
4. **PT 9.2.0 Pre-NAT ACL Quirk (vs. Real ASA 8.3+):** Verified live via `hitcnt` that Packet Tracer 9.2.0 evaluates inbound ACLs against the pre-NAT mapped IP (`10.105.30.101 eq www hitcnt=5`) rather than the post-NAT real IP (`172.30.0.11 eq www hitcnt=0`). Also documented CLI parser differences (`443` vs. `https`, `4500` vs. `non500-isakmp`, no trailing `log`).

Final `outside1_access_in` policy permits only `tcp/80` and `tcp/443` to `10.105.30.101`, `udp/500` and `udp/4500` to `10.105.30.104`, and explicit `deny ip any any`, saved to startup-config (`2134 bytes [OK]`). Verified `Malicious-User` blocked (100% loss) and `Good-User` loading `http://10.105.30.101`.

Full write-up and all 10 proof screenshots: [`docs/lab02-isa3000-dmz-hardening.md`](docs/lab02-isa3000-dmz-hardening.md)

![ISA-3000 IT DMZ OT Topology](assets/isa3000-dmz/isa3000-topology.png)

![ISA-3000 ACL Hit Count Proof](assets/isa3000-dmz/isa3000-acl-hitcnt-proof.png)

---

## Roadmap (Phase 2 Planned)

- **CyberObserver Threat Mitigation Lab:** Baseline OT asset inventory, simulated anomaly triggers, and incident triage aligned with plant-floor safety priorities.
- **PROFINET PLC / HMI Automation Lab:** Dedicated real-time Layer-2 VLAN containment paired with supervisory HMI state monitoring.

---

## Repository Structure

```text
OT-ICS-Cybersecurity-Labs-PT92/
  .gitignore
  README.md
  docs/
    lab01-data-historian.md
    lab02-isa3000-dmz-hardening.md
  assets/
    data-historian/          (7 metadata-stripped PNGs)
    isa3000-dmz/             (10 metadata-stripped PNGs)
```
