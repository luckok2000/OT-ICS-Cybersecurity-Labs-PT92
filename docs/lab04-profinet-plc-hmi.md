# Lab 04: Profinet PLC/HMI Control & Purdue Model Levels 0-5

**Environment:** Cisco Packet Tracer 9.2.0 (December 2026 release) | **Back to:** [Repository Overview](../README.md)

> **Binary & Credential Policy:** No `.pkt` or `.pka` project binaries, real credentials, or lab secrets are committed to this repository.

---

## 1. Objective & Purdue Model Mapping

This lab validates bidirectional **PROFINET** industrial control between a supervisory **HMI** (`HMI-PT`), a field **PLC** (`PLC-PT`), and a physical process actuator (`LED ACTUATOR`) organized across the **Purdue Model (Levels 0-5)** in Packet Tracer 9.2.0's `Profinet_PLC_HMI` topology.

| Purdue Level | Zone | Lab Device / Asset | Addressing / MAC | Role |
| :--- | :--- | :--- | :--- | :--- |
| **Level 5 / 4** | Enterprise Zone | Enterprise & Business Logistics | (Logical boundary) | Corporate IT plane isolated above IDMZ |
| **Level 3.5** | Industrial DMZ (IDMZ) | Demilitarized Zone | (Logical airlock) | Separates IT from OT operations |
| **Level 3** | Site Manufacturing Operations | `IE-3400` (`IE Switch`) | Rugged Ethernet switch | Connects supervisory & control traffic |
| **Level 2** | Area Supervisory Control | `Workstation` (`PC-PT`) & `HMI-PT` | `HMI`: `192.168.1.10/24` (`0006.2A62.E020`) | Runs `PT Industrial Automation App` & operator panel |
| **Level 1** | Basic Control | `PLC-PT` (`PLC`) | `PLC`: `192.168.1.5/24` (`0002.4ACE.032E`) | Cyclic field controller (`1000 ms` update interval) |
| **Level 0** | Process | `LED ACTUATOR` | Direct I/O link to `PLC-PT` | Physical output indicator driven by PLC logic |

### Addressing Hygiene Note (RFC 1918 vs. Lab 03)
Unlike [Lab 03's Cisco sample topology](lab03-cyberobserver-threat-mitigation.md) (which uses non-RFC 1918 public space `1.1.1.0/24` and `2.1.1.0/24`), this lab properly uses **RFC 1918 private addressing** (`192.168.1.10/24` for `HMI` and `192.168.1.5/24` for `PLC`).

---

## 2. Step-by-Step Configuration & Verification

### Step 1: Converged Purdue Model Topology
Confirm all Ethernet and field I/O links across `IE-3400`, `Workstation`, `HMI-PT`, `PLC-PT`, and `LED ACTUATOR` converge to green link status.

![Purdue Model Levels 0-5 Profinet Topology](../assets/profinet-plc-hmi/profinet-purdue-topology.png)

### Step 2: PROFINET Device Discovery
From `Workstation` -> **Desktop** -> **PT Industrial Automation App** -> **Devices -> Discover and Config**, clicking **Discover** enumerates both field nodes:
- **`HMI`**: `0006.2A62.E020`, `192.168.1.10/24`, initial `Frequency (ms): -1`, `Controller: true`
- **`PLC`**: `0002.4ACE.032E`, `192.168.1.5/24`, initial `Frequency (ms): -1`, `Controller: false`, `GSD: None`

![PT Industrial Automation App Device Discovery](../assets/profinet-plc-hmi/profinet-device-discovery.png)

### Step 3: Cyclic Update & Controller Binding
Configure the PLC to exchange cyclic real-time updates with the HMI controller:
- Set **PLC `Frequency (ms)`** to **`1000`** (1-second deterministic poll cycle in this lab).
- Leave **`GSD`** (General Station Description) set to **`None`**.
- Enter **`Controller IP: 192.168.1.10`** and click **Upload** to push the controller binding to `PLC-PT`.

![PLC Cyclic Frequency and Controller IP Configured](../assets/profinet-plc-hmi/profinet-plc-configured.png)

### Step 4: Live Actuation Proof (START -> ON)
Open the `HMI Control Panel` and click **`START`**. Both the supervisory **`ACTUATOR STATUS`** indicator (Level 2) and the physical **`LED ACTUATOR`** (Level 0) illuminate green, proving command delivery from HMI through `IE-3400` to `PLC-PT` and out to physical I/O.

![HMI START Active and Level 0 LED Glowing Green](../assets/profinet-plc-hmi/profinet-hmi-actuator-on.png)

### Step 5: Live Actuation Proof (STOP -> OFF)
Click **`STOP`** on the `HMI Control Panel`. Both **`ACTUATOR STATUS`** and the Level 0 **`LED ACTUATOR`** return immediately to OFF, confirming reliable bidirectional HMI-PLC-Actuator control.

![HMI STOP Active and Level 0 LED Turned Off](../assets/profinet-plc-hmi/profinet-hmi-actuator-off.png)

---

## 3. Key Defensive Takeaways

- **Contain PROFINET Inside Cell/Area Zones:** Real-time PROFINET control frames operate at low latency with minimal native authentication. Keep Level 0-2 traffic inside dedicated VLANs on rugged switches (`IE-3400`) and enforce strict IDMZ boundaries at Level 3.5.
- **Protect Engineering Workstations:** Anyone who reaches `Workstation` (`PT Industrial Automation App`) can modify PLC update frequency, reassign controller IPs, or upload new firmware and Ladder Logic. Restrict access with MFA, jump hosts, and least-privilege firewalling.
- **Pair Logical Controls With Physical Safety:** Real plants back up HMI/PLC stop buttons with hardwired Layer-1 emergency stop circuits independent of Ethernet communications.
