# Lab 07: IEC 61850 Sampled Values (SV) Waveform Stream

**Environment:** Cisco Packet Tracer 9.2.0 (December 2026 release) | **Back to:** [Repository Overview](../README.md)

> **Binary & Credential Policy:** No `.pkt` or `.pka` project binaries, real credentials, or lab secrets are committed to this repository.

---

## 1. Objective & Protocol Summary

This lab inspects **IEC 61850 Sampled Values (SV)** Layer 2 multicast streaming in Cisco Packet Tracer 9.2.0 (`SV.pkt`). Like GOOSE, SV eliminates IP/TCP encapsulation (Layers 3-7 blank) to deliver continuous waveform readings directly across the local substation Ethernet bus.

| Parameter | Verified Lab Value |
| :--- | :--- |
| **Protocol** | IEC 61850 Sampled Values (SV) |
| **Layer & Transport** | Layer 2 multicast (zero IP/TCP; Layers 3-7 blank) |
| **Destination Multicast MAC** | `010C.CD04.0001` |
| **Payload Behavior** | Continuous waveform readings over raw Ethernet |

---

## 2. Step-by-Step Verification

### Step 1: Lab Topology (`SvPublisher` to `SvSubscriber`)
Baseline topology linking `SvPublisher` to `SvSubscriber` with the lab instructions panel.

![SV Publisher to Subscriber Topology](../assets/sv/sv-01-topology.png)

### Step 2: Subscriber PDU Layer 2 Accepted (`010C.CD04.0001`)
PDU inspection on `SvSubscriber` confirms Layer 2 accepts the continuous SV multicast frames destined for `010C.CD04.0001` with Layers 3-7 blank.

![SV Subscriber PDU Layer 2 Accepted](../assets/sv/sv-02-subscriber-pdu-l2-accepted.png)

---

## 3. Key Defensive Takeaways

- **Non-Routable Layer 2 Control Exposure:** SV carries zero IP/TCP headers, so Layer 3 perimeter firewalls cannot inspect or stop spoofed waveform frames inside the local VLAN.
- **Process-Bus Protection:** Isolate SV traffic onto dedicated substation VLANs, shut down unused switch ports, lock physical cabinets, and apply Layer 2 switch controls to protect waveform integrity.
