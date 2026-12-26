# Lab 01: Data Historian & 6-Protocol OT Telemetry

**Environment:** Cisco Packet Tracer 9.2.0 (December 2026 release) | **Back to:** [Repository Overview](../README.md)

> **Binary & Credential Policy:** No `.pkt` or `.pka` project binaries or authentication secrets are committed to this repository.

---

## 1. Objective & Architecture

This lab verifies multi-protocol **Operational Technology (OT)** telemetry aggregation on a **Cisco IE-9320** industrial hub topology connecting **10 devices**. A central collector (`PLC_Collector`) polls or subscribes to both factory-automation and electric-substation protocols, forwarding normalized values to `Data Historian0`. An operator views live trends through the `Supervisory Workstation` without querying field controllers directly.

![Converged 6-Protocol Data Historian Topology](../assets/data-historian/ot-historian-topology.png)

---

## 2. Ordered Startup Workflow (10-Device Hub)

Starting the simulation cleanly requires launching scripts in **two ordered groups** so listeners and databases initialize before clients begin polling:

1. **Group 1 (Servers, Publishers & Historian Backend):** Start the JavaScript backends on the protocol servers/publishers and `Data Historian0` via each device's **Programming** tab.
   - Note for Packet Tracer **Thing** devices: the **Programming** tab is hidden behind the **Advanced** button in the device window.
2. **Group 2 (Collector & Polling Clients):** Start `PLC_Collector` and active polling clients after Group 1 is running so initial connections succeed without missed handshakes.

### Operational Note (UI Dropdown Repopulation)
If the `Supervisory Workstation` application window is closed and reopened during a session, the device selector dropdown can appear empty. Restarting the backend service and logging out and back into the app repopulates the active device list cleanly.

---

## 3. Verified Ingestion & Multi-Protocol Collection

`Data Historian0` listens for incoming CIP payloads from `PLC_Collector` and writes timestamped readings directly into its internal time-series database.

![Data Historian0 JavaScript Ingestion Routine](../assets/data-historian/ot-historian-ingest-script.png)

`PLC_Collector` consolidates polling and publish/subscribe handlers across factory and substation protocols within one JavaScript orchestration script.

![PLC_Collector Multi-Protocol Aggregation Script](../assets/data-historian/ot-plc-collector-6-protocol-script.png)

Live serial output on `CIPClient` confirmed active tag exchange (`onReceive={"tag_1":1,"tag_2":10} from 10.0.0.2`).

![CIPClient Live Serial Output](../assets/data-historian/ot-cip-client-live-output.png)

---

## 4. Six Simultaneous Live OT/ICS Protocols

Logged into `Supervisory Workstation`, live time-series charts rendered all **6 simultaneous OT/ICS protocols** collected through `Data Historian0`:

| Protocol | Domain | Port / Layer | Verified Tag | Security Context |
| :--- | :--- | :--- | :--- | :--- |
| **CIP (EtherNet/IP)** | Factory Automation | `TCP/44818`, `UDP/2222` | `tag_1` | Legacy deployments lack built-in authentication/encryption; isolate inside OT VLANs. |
| **Modbus TCP** | Factory / Field I/O | `TCP/502` | `Bit_2` | Cleartext register read/write with zero login; never expose directly to IT or WAN. |
| **OPC-UA** | Industrial Bridge | `TCP/4840` | `my_val1` | Supports X.509 certificates, TLS, and user auth when Sign & Encrypt mode is enabled. |
| **IEC 61850 GOOSE** | Substation Protection | Layer-2 Multicast (`0x88B8`) | `amp_pos` | Sub-4 ms relay trip signaling; contain strictly inside dedicated substation switches. |
| **IEC 61850 SV** | Substation Metering | Layer-2 Multicast (`0x88BA`) | `VA` | High-rate digitized voltage/current waveforms requiring precision timing (PTP). |
| **IEC 61850 MMS** | Substation SCADA | `TCP/102` | `data1` | Routed client/server reporting; restrict strictly to authorized SCADA servers via firewall. |

### Individual Protocol Verification Charts

![Supervisory Workstation GOOSE Telemetry Chart](../assets/data-historian/ot-supervisory-goose-chart.png)

![Supervisory Workstation CIP Telemetry Chart](../assets/data-historian/ot-supervisory-cip-chart.png)

### Combined 6-Protocol Hero Dashboard

All six telemetry streams (`CIP@tag_1`, `ModbusDevice@Bit_2`, `OPCUA@my_val1`, `GoosePublisher@amp_pos`, `SvPublisher@VA`, and `MMSServer@data1`) rendered simultaneously:

![6-Protocol Live OT Telemetry Dashboard](../assets/data-historian/ot-historian-6-protocol-hero.png)

---

## 5. Key Defensive Takeaways

- **Buffer OT Telemetry:** Corporate IT dashboards and analytics should read from a **Data Historian** placed inside a segmented DMZ (IDMZ), never by polling PLCs or relays directly.
- **Match Controls to Protocol Layer:** IP/port firewall rules protect `TCP/502` (Modbus), `TCP/102` (MMS), and `TCP/4840` (OPC-UA), while Layer-2 multicast protocols (**GOOSE**, **SV**) require VLAN and switch-level containment.
- **Default-Deny Exposure:** Pair telemetry collection with strict industrial perimeter enforcement as implemented in [Lab 02: ISA-3000 Firewall Audit & Hardening](lab02-isa3000-dmz-hardening.md).
