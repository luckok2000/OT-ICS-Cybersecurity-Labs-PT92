# Lab 05: IEC 61850 GOOSE Layer 2 Multicast & Subscriber Verification

**Environment:** Cisco Packet Tracer 9.2.0 (December 2026 release) | **Back to:** [Repository Overview](../README.md)

> **Binary & Credential Policy:** No `.pkt` or `.pka` project binaries, real credentials, or lab secrets are committed to this repository.

---

## 1. Objective & Protocol Summary

This lab validates **IEC 61850 GOOSE** (*Generic Object Oriented Substation Event*) Layer 2 multicast publishing and subscriber binding in Cisco Packet Tracer 9.2.0 (`Goose.pkt`). It proves why Layer 2 substation traffic bypasses IP/TCP headers completely and demonstrates the BEFORE/AFTER PDU behavior when a subscriber service is unbound versus active.

| Parameter | Verified Lab Value |
| :--- | :--- |
| **Protocol** | IEC 61850 GOOSE |
| **Layer & Transport** | Layer 2 multicast (zero IP/TCP; Layers 3-7 blank) |
| **Destination Multicast MAC** | `010C.CD01.0001` |
| **Transmit Interval** | `delay(5000)` ms |
| **Interface Binding** | `FastEthernet0` |
| **BEFORE State (Unbound)** | Dropped: `"The device does not have a service that accepts this frame"` |
| **AFTER State (Bound)** | Accepted: `"GOOSE subscriber receives data"` |

---

## 2. Step-by-Step Verification

### Step 1: Lab Topology (`GoosePublisher` to `GooseSubscriber`)
Baseline topology linking `GoosePublisher` directly to `GooseSubscriber` with the lab instructions panel.

![GOOSE Publisher to Subscriber Topology](../assets/goose/goose-01-topology.png)

### Step 2: Publisher Script (`FastEthernet0`, `delay(5000)` ms)
`GoosePublisher` `main.js` binds to `FastEthernet0` and transmits GOOSE frames every `5000` ms using Layer 2 multicast destination `010C.CD01.0001`.

![GOOSE Publisher main.js Script](../assets/goose/goose-02-publisher-script.png)

### Step 3: Subscriber PDU Inspection - Layer 1 Receive
Inspecting the inbound PDU at `GooseSubscriber` confirms Layer 1 receives the Ethernet frame addressed to multicast `010C.CD01.0001` with Layers 3-7 blank.

![GOOSE Subscriber PDU OSI Layer 1](../assets/goose/goose-03-subscriber-pdu-l1.png)

### Step 4: BEFORE Proof - Layer 2 Frame Drop (Unbound Subscriber)
Before starting the subscriber script, `GooseSubscriber` drops the incoming GOOSE frame at Layer 2 with `"The device does not have a service that accepts this frame"`.

![GOOSE Subscriber PDU Layer 2 Drop Before Binding](../assets/goose/goose-04-subscriber-pdu-l2-drop.png)

### Step 5: Subscriber Script Activation
`GooseSubscriber` `main.js` registers the GOOSE listener service bound to `FastEthernet0`.

![GOOSE Subscriber main.js Script](../assets/goose/goose-05-subscriber-script.png)

### Step 6: AFTER Proof - Accepted PDU Envelope
With the subscriber service running, the Simulation envelope arrives at `GooseSubscriber` marked accepted.

![GOOSE Subscriber Accepted Envelope](../assets/goose/goose-06-subscriber-envelope-accepted.png)

### Step 7: AFTER Proof - Layer 2 Frame Accepted
Opening the inbound PDU confirms Layer 2 processing succeeds with `"GOOSE subscriber receives data"` while Layers 3-7 remain blank.

![GOOSE Subscriber PDU Layer 2 Accepted](../assets/goose/goose-07-subscriber-pdu-l2-accepted.png)

---

## 3. Key Defensive Takeaways

- **Layer 2 Physical & LAN Exposure:** Because GOOSE frames use multicast MAC `010C.CD01.0001` with blank Layers 3-7, standard Layer 3 firewalls cannot inspect or drop spoofed frames inside the same broadcast domain.
- **Containment Controls:** Keep GOOSE traffic inside strictly isolated OT VLANs, disable unused switch ports, lock physical substation cabinets, and enforce Layer 2 port security or physical link demarcation on critical bays.
