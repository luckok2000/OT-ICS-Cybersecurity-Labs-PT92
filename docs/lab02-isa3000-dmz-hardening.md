# Lab 02: ISA-3000 Industrial Firewall Audit, Debugging & Hardening

**Environment:** Cisco Packet Tracer 9.2.0 (December 2026 release) | **Back to:** [Repository Overview](../README.md)

> **Binary & Credential Policy:** No `.pkt` or `.pka` project binaries, real credentials, or lab keys are committed to this repository.

---

## 1. Platform, Zones & Static 1-to-1 NAT Inventory

- **Hardware / OS:** `ISA-3000-2C2F`, Cisco **ASA `9.16(2)3`**
- **Topology Overview:** Isolates untrusted IT/WAN (`outside1`) from DMZ services (`inside1`) and plant-floor OT (`inside2`), with additional dual-zone `ASA4`/`ASA5` sub-enclaves.

![ISA-3000 IT DMZ OT Topology](../assets/isa3000-dmz/isa3000-topology.png)

### Security Zone Table

| Interface | Zone Name (`nameif`) | Security Level | IPv4 / Mask | Status / Role |
| :--- | :--- | :---: | :--- | :--- |
| `GigabitEthernet1/1` | `outside1` | `0` | `12.105.30.2/24` | Up - Untrusted IT / WAN uplink |
| `GigabitEthernet1/2` | `inside1` | `50` | `172.30.0.1/24` | Up - Industrial DMZ services |
| `GigabitEthernet1/4` | `inside2` | `100` | `173.30.0.1/24` | Up - High-trust OT zone |
| `Management1/1` | `management` | `100` | `192.168.1.1/24` | `shutdown` (not active on canvas) |

### Static 1-to-1 NAT Mappings (`inside1` <-> `outside1`)

| Object Name | Real DMZ IP (`inside1`) | Mapped Public IP (`outside1`) | Service |
| :--- | :--- | :--- | :--- |
| `modbus_server` | `172.30.0.10` | `10.105.30.100` | Modbus TCP (should stay blocked from IT) |
| `web_server` | `172.30.0.11` | `10.105.30.101` | HTTP (`tcp/80`) / HTTPS (`tcp/443`) |
| `AAA_server` | `172.30.0.12` | `10.105.30.102` | Internal AAA authentication |
| `vpn_server` | `172.30.0.14` | `10.105.30.104` | IPsec IKE (`udp/500`) / NAT-T (`udp/4500`) |
| `mms_server` | `172.30.0.15` | `10.105.30.105` | IEC 61850 MMS (should stay blocked from IT) |

![ISA-3000 Baseline Interface Config and Static NAT](../assets/isa3000-dmz/isa3000-baseline-config-and-nat.png)

---

## 2. Audit Findings & Root-Cause Analysis

### Audit Finding 1: Wide-Open Inbound ACLs on All 4 Interfaces
The baseline running config shipped with all four inbound access lists wide open (`extended permit ip any any`), completely neutralizing ASA security-level isolation:
- `outside1_access_in`
- `inside1_access_in`
- `outside2_access_in`
- `inside2_access_in`

Initial hardening targeted the real DMZ IPs (`172.30.0.11`, `172.30.0.14`) followed by an explicit `deny ip any any`, immediately verifying zero unauthorized access from `Malicious-User`.

![Initial outside1_access_in Hardening Targeting Real DMZ IPs](../assets/isa3000-dmz/isa3000-acl-before.png)

![Malicious-User Blocked from DMZ Modbus NAT and OT Admin](../assets/isa3000-dmz/isa3000-malicious-user-blocked.png)

### Audit Finding 2: Off-Subnet Static Return Routes
While testing legitimate `Good-User` HTTP reachability, upstream inspection on `VPN Server Outside` confirmed `10.105.30.0/24` routed cleanly toward `12.105.30.2`, exposing a mismatch on the ISA-3000: static routes for `11.105.30.0/24` and `13.105.30.0/24` pointed to off-subnet next-hop `11.105.30.1` instead of the directly connected upstream router `12.105.30.1`.

![Upstream Router Route Verification](../assets/isa3000-dmz/isa3000-wan-router-route-check.png)

Both routes were corrected on `outside1` to point to `12.105.30.1`:

![ISA-3000 Static Return Route Fix](../assets/isa3000-dmz/isa3000-route-fix.png)

### ASA Engineering Finding 3: Automatic `access-group` Unbinding
Removing the final Access Control Entry (ACE) from `outside1_access_in` automatically unbound `access-group outside1_access_in in interface outside1`. This caused every subsequent rule check to remain at `hitcnt=0` and reverted `outside1` to the default lower-to-higher (`0` -> `50`/`100`) implicit drop until the ACL was explicitly rebound to `outside1`.

---

## 3. Verified Packet Tracer 9.2.0 Quirk: Pre-NAT ACL Evaluation

A key simulator-vs-hardware difference was confirmed live via `show access-list` hit counters:

- **Packet Tracer 9.2.0 Behavior (Pre-NAT Match):** Evaluates inbound ACLs on `outside1` against the **pre-NAT mapped public IP** (`10.105.30.101 eq www` incremented to **`hitcnt=5`**), while the rule targeting the real internal DMZ IP (`172.30.0.11 eq www`) stayed at **`hitcnt=0`**.
- **Real Cisco ASA 8.3+ Behavior (Post-NAT Match):** On production ASA `8.3+` software, `un-NAT` occurs before the inbound ACL lookup, so ACLs reference the **real post-NAT destination IP** (`172.30.0.11`).

Documenting both behaviors prevents confusion when translating Packet Tracer labs directly into production ASA change tickets.

### Additional PT 9.2.0 CLI Parser Quirks Noted
- Requires numeric port **`443`** on input (rejects the keyword `https`).
- Requires numeric port **`4500`** on input (rejects `non500-isakmp` during entry, even though display output may render the name).
- Rejects the trailing **`log`** keyword on ACE entries in this simulated ASA image.

![Updating outside1_access_in for Pre-NAT Mapped IP 10.105.30.101](../assets/isa3000-dmz/isa3000-pre-nat-acl-update.png)

---

## 4. Final Hardened Policy & Verification Proof

After rebinding `access-group outside1_access_in in interface outside1`, cleaning up stale `172.30.0.x` ACEs, updating NAT-T to `udp eq 4500`, and keeping the explicit `deny ip any any` catch-all, the final `outside1_access_in` policy permits strictly:

```text
access-list outside1_access_in extended permit tcp any host 10.105.30.101 eq www
access-list outside1_access_in extended permit tcp any host 10.105.30.101 eq 443
access-list outside1_access_in extended permit udp any host 10.105.30.104 eq isakmp
access-list outside1_access_in extended permit udp any host 10.105.30.104 eq 4500
access-list outside1_access_in extended deny ip any any
```

### Live Verification Results
- **`Malicious-User` (Unauthorized IT):** Blocked to DMZ Modbus NAT (`10.105.30.100`, 100% request timeout) and blocked to OT Admin (`173.30.0.10`, destination host unreachable).
- **`Good-User` (Authorized Web):** Successfully loads `http://10.105.30.101` through `ISA-3000` NAT and ACL inspection.
- **Live Hit Counter Proof:** `show access-list` shows **`hitcnt=5`** on `permit tcp any host 10.105.30.101 eq www` and **`hitcnt=7`** on `inside1_access_in`, while stale `172.30.0.11` rules stayed at `hitcnt=0`.
- **Persistence:** Saved to startup-config via `write memory` (`2134 bytes copied [OK]`).

**Before Fix (`Request Timeout` Prior to Route & Pre-NAT ACL Remediation):**
![Good-User HTTP Request Timeout Before Fix](../assets/isa3000-dmz/isa3000-good-user-timeout-before.png)

**After Fix (Authorized HTTP Allowed Through Pre-NAT ACL & Corrected Return Routes):**
![Good-User HTTP Access Proof](../assets/isa3000-dmz/isa3000-good-user-http-proof.png)

![ISA-3000 Live ACL Hit Count Proof](../assets/isa3000-dmz/isa3000-acl-hitcnt-proof.png)

![Final ACL Cleanup and Startup Config Save](../assets/isa3000-dmz/isa3000-acl-cleanup-saved.png)

---

## 5. Production Hardening Recommendations

- Apply explicit least-privilege egress and east-west ACLs on `inside1_access_in`, `inside2_access_in`, and `outside2_access_in` to eliminate remaining `permit ip any any` placeholders.
- Deploy out-of-band management with SSHv2, centralized AAA (TACACS+/RADIUS), and Syslog forwarding to a dedicated SIEM.
- On real ASA `8.3+` hardware, always verify ACL destination addresses against **real post-NAT IPs** via `packet-tracer` prior to change windows.
