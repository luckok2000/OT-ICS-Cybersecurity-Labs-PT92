# Lab 06: IEC 61850 MMS (TCP Port 102) Supervisory Exchange

**Environment:** Cisco Packet Tracer 9.2.0 (December 2026 release) | **Back to:** [Repository Overview](../README.md)

> **Binary & Credential Policy:** No `.pkt` or `.pka` project binaries, real credentials, or lab secrets are committed to this repository.

---

## 1. Objective & Protocol Summary

This lab verifies **IEC 61850 MMS** (*Manufacturing Message Specification*) supervisory communication over IP and **TCP port 102** in Cisco Packet Tracer 9.2.0 (`MMS.pkt`). Think of MMS as the **control-room clipboard**: unlike raw Layer 2 GOOSE/SV pulses, MMS exchanges structured, named readings over routable TCP/IP.

| Parameter | Verified Lab Value |
| :--- | :--- |
| **Protocol** | IEC 61850 MMS |
| **Layer & Transport** | Layer 3/4 IP + TCP port `102` |
| **Verified Server Values** | `data1=123.45`, `data2=234.56` |
| **Sample Lab Addressing Quirk** | Uses public IP `1.1.1.1` instead of RFC 1918 private space |

---

## 2. Step-by-Step Verification

### Step 1: Lab Topology (`MMSServer` to `MMSClient`)
Baseline topology connecting `MMSServer` and `MMSClient` over IP/TCP port `102`.

![MMS Server to Client Topology](../assets/mms/mms-01-topology.png)

### Step 2: MMS Server Script (`data1=123.45`, `data2=234.56`)
`MMSServer` `main.js` exposes structured metrics `data1=123.45` and `data2=234.56` over TCP port `102`.

![MMS Server main.js Script](../assets/mms/mms-02-server-script.png)

### Step 3: MMS Client Script (Quirk: `1.1.1.1` Public IP)
`MMSClient` `main.js` initiates a TCP connection to `1.1.1.1` on port `102` to query `data1`. Note the Packet Tracer sample lab quirk using public IP `1.1.1.1` instead of RFC 1918 private addressing.

![MMS Client main.js Script](../assets/mms/mms-03-client-script.png)

---

## 3. Key Defensive Takeaways

- **Open TCP 102 Window (Routable L3/L4 Exposure):** Because MMS runs over IP and TCP port `102`, any flat IT-to-OT route or overly permissive firewall rule exposes substation telemetry and control paths across routed networks.
- **Addressing & Zone Hygiene:** In real deployments, replace non-RFC 1918 placeholders such as `1.1.1.1` with proper private addressing, broker supervisory reads through an Industrial DMZ / Data Historian, and restrict TCP `102` strictly by explicit allowlist.
