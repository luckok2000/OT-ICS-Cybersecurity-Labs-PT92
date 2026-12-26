# Lab 03: CyberObserver Automated OT Threat Detection & Containment

**Environment:** Cisco Packet Tracer 9.2.0 (December 2026 release) | **Back to:** [Repository Overview](../README.md)

> **Binary & Credential Policy:** No `.pkt` or `.pka` project binaries, real credentials, or lab secrets are committed to this repository. The canvas instruction note containing sample lab access values was cropped out of the topology screenshot.

---

## 1. Objective & Topology

This lab validates closed-loop, **SOAR-style** automated threat detection and containment using **Cisco CyberObserver** (`PT-CyberObserver0`) on Packet Tracer 9.2.0's `CyberObserver_Threat_Mitigation` topology (`ISR4331` `Router0`, two `2960-24TT` switches `Switch0`/`Switch1`, `PT-CyberObserver0` at `1.1.1.2`, `Admin` at `1.1.1.3`, `PC1` at `2.1.1.2`, `Server0` at `2.1.1.3`, and an untrusted `Rogue` endpoint at `1.1.1.4`).

| Device | Model | Role | Lab IPv4 |
| :--- | :--- | :--- | :--- |
| `PT-CyberObserver0` | CyberObserver | OT monitoring, asset inventory & automated mitigation controller | `1.1.1.2` |
| `Admin` | `PC-PT` | Authorized operator workstation accessing controller web UI | `1.1.1.3` |
| `Switch1` | `2960-24TT` | Access switch hosting CyberObserver, `Admin`, and plug-in point for `Rogue` | `1.1.1.5` |
| `Router0` | `ISR4331` | Enforcement router receiving dynamic ACL push (`Cyber_Observer_Mitigation_Acl`) | `1.1.1.1` / `2.1.1.1` |
| `Switch0` | `2960-24TT` | Protected segment switch | `2.1.1.6` |
| `PC1` / `Server0` | `PC-PT` / `Server-PT` | Protected internal endpoints | `2.1.1.2` / `2.1.1.3` |
| `Rogue` | `PC-PT` | Simulated unauthorized plug-in host | `1.1.1.4` |

---

## 2. 8-Step Automated Containment Proof Chain

### Step 1: Converged Topology with Rogue Connected
After connecting `Rogue` to `Switch1`, all links converge across both segments routed through `Router0` (`ISR4331`).

![CyberObserver Threat Mitigation Topology](../assets/cyberobserver/cyberobserver-topology.png)

### Step 2: Pre-Configured CLI Credential Binding
CyberObserver binds a managed CLI credential profile (`704fa464-fb4c-485a-a74b-979d15fe6003`, description `Router0`) so it can authenticate to `Router0` programmatically during incident response. No plaintext secrets appear in the table.

![CyberObserver CLI Credentials Table](../assets/cyberobserver/cyberobserver-cli-credential.png)

### Step 3: Baseline Inventory (6 Managed Devices)
Prior to plugging in `Rogue`, CyberObserver maintains a clean baseline of **6 Managed devices**: `Admin` (`1.1.1.3`), `PC1` (`2.1.1.2`), `Server0` (`2.1.1.3`), two `2960-24TT` switches (`1.1.1.5`, `2.1.1.6`), and `Router` (`ISR4331`, `2.1.1.1`).

![CyberObserver Baseline Inventory](../assets/cyberobserver/cyberobserver-baseline-inventory.png)

### Step 4: Dynamic `<rogue_device>` Mitigation Playbook
Opening `Router`'s **Update Network Device** modal reveals the pre-staged CLI containment template. When CyberObserver flags a threat, it substitutes `<rogue_device>` dynamically and pushes `Cyber_Observer_Mitigation_Acl` inbound on both `GigabitEthernet0/0/0` and `GigabitEthernet0/0/1`:

```text
interface GigabitEthernet0/0/0
 ip access-group Cyber_Observer_Mitigation_Acl in

interface GigabitEthernet0/0/1
 ip access-group Cyber_Observer_Mitigation_Acl in

ip access-list extended Cyber_Observer_Mitigation_Acl
 deny ip host <rogue_device> any
 permit ip any any
```

![CyberObserver Dynamic Mitigation Playbook](../assets/cyberobserver/cyberobserver-mitigation-playbook.png)

### Step 5: Rogue Endpoint Detected in Inventory
Once `Rogue` (`1.1.1.4`) connects to `Switch1`, CyberObserver discovers it automatically and changes its **Collection Status** to **`Rogue`** while all 6 baseline devices remain `Managed`.

![CyberObserver Rogue Device Detected](../assets/cyberobserver/cyberobserver-rogue-detected.png)

### Step 6: Live Dashboard Threat Alert
The CyberObserver Dashboard **Network Issues** panel logs the active incident automatically: **`Name: Threat`**, **`Description: A rogue device is detected in the network.`**, **`Source: 1.1.1.4`**.

![CyberObserver Dashboard Threat Alert](../assets/cyberobserver/cyberobserver-dashboard-alert.png)

### Step 7: Zero-Touch ACL Push Verified on `Router0` CLI
On `Router0` CLI, `show access-lists` transitions from an empty baseline (no ACLs configured) to an automatically provisioned extended ACL isolating `1.1.1.4` while keeping legitimate traffic flowing (`319 match(es)`):

```text
Extended IP access list Cyber_Observer_Mitigation_Acl
    10 deny ip host 1.1.1.4 any
    20 permit ip any any (319 match(es))
```

![Router0 Auto-Pushed Mitigation ACL](../assets/cyberobserver/cyberobserver-router-acl-before-after.png)

### Step 8: Containment Proof (`Rogue` Blocked 4/4)
Attempting to reach protected host `PC1` (`2.1.1.2`) from `Rogue` (`1.1.1.4`) fails immediately with `Reply from 1.1.1.1: Destination host unreachable.` (**4/4 packets lost, 100% loss**), proving automated Layer-3 containment without interrupting authorized hosts.

![Rogue Ping Blocked 100 Percent Loss](../assets/cyberobserver/cyberobserver-rogue-blocked-proof.png)

---

## 3. Real-World Engineering Note: Addressing Hygiene

This Cisco sample topology uses **public IP space** (`1.1.1.0/24` and `2.1.1.0/24`, where `1.1.1.1` is globally routed **Cloudflare DNS**). That works safely inside an isolated Packet Tracer simulation, **but production OT/IT networks must strictly use RFC 1918 private addressing** (`10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16`) or RFC 5737 documentation ranges for lab write-ups to prevent routing conflicts and accidental egress collisions.

---

## 4. Key Defensive Takeaways

- **Automated Containment Cuts Dwell Time:** Pairing continuous inventory monitoring with pre-approved router ACL templates drops rogue lateral movement seconds after plug-in rather than waiting for manual triage.
- **Least-Privilege Playbooks Matter:** The `<rogue_device>` template scopes isolation solely to the offending host (`deny ip host 1.1.1.4 any`) while permitting legitimate plant traffic (`permit ip any any`).
- **Production Controls:** Complement automated ACL response with 802.1X / port security, disabled unused switch ports, encrypted Southbound management (SSHv2/HTTPS), and centralized Syslog/SIEM correlation.
