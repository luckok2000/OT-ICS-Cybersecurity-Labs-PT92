# OT/ICS Cybersecurity Labs (Cisco Packet Tracer 9.2.0)

Hands-on **Operational Technology (OT)** and **Industrial Control Systems (ICS)** security labs built and verified in **Cisco Packet Tracer 9.2.0 (December 2026 release)**. Across **9 labs and 55 metadata-stripped proof screenshots**, this repository documents multi-protocol OT telemetry, industrial firewall hardening, automated threat containment, PROFINET PLC/HMI control, IEC 61850 substation protocols, IEEE 1588 PTP clock failover, and IE-3400 REP ring redundancy.

> **Repository Hygiene & OPSEC Notice:** All `.pkt` and `.pka` project binaries are excluded via `.gitignore` and kept strictly local. Screenshots were inspected for sensitive data, excluding unmasked credentials, temporary mount paths, and local user identifiers. Every PNG in `assets/` was losslessly stripped of non-essential metadata chunks (`tEXt`, `zTXt`, `iTXt`, `eXIf`, `pHYs`, `tIME`) with zero pixel recompression.

---

## Lab Index

| Lab | Title | Platform / Protocols | Key Engineering Outcomes |
| :--- | :--- | :--- | :--- |
| **[Lab 01](docs/lab01-data-historian.md)** | Data Historian & 6-Protocol OT Telemetry | `IE-9320`, `PLC_Collector`, `Data Historian0`, `Supervisory Workstation`, CIP, Modbus TCP (`502`), OPC-UA, IEC 61850 GOOSE / SV / MMS (`102`) | Ordered startup of 10-device hub topology; live dashboard displaying 6 simultaneous OT/ICS protocol charts; documented UI refresh workflow. |
| **[Lab 02](docs/lab02-isa3000-dmz-hardening.md)** | ISA-3000 Industrial Firewall Audit, Debugging & Hardening | `ISA-3000-2C2F`, ASA `9.16(2)3`, Static 1-to-1 NAT, ACLs, Static Routing | Remediated 4 wide-open `permit ip any any` ACLs and off-subnet return routes; caught automatic `access-group` unbinding; verified PT 9.2.0 pre-NAT ACL matching via `hitcnt`; saved hardened policy (`2134 bytes [OK]`). |
| **[Lab 03](docs/lab03-cyberobserver-threat-mitigation.md)** | CyberObserver Automated OT Threat Detection & Containment | `PT-CyberObserver0`, `ISR4331` `Router0`, `2960-24TT`, dynamic ACL playbook | Closed-loop SOAR-style containment: 6-device baseline, Rogue `1.1.1.4` flagged on dashboard, automatic `Cyber_Observer_Mitigation_Acl` push on `Router0`, verified `4/4` (`100% loss`) block. |
| **[Lab 04](docs/lab04-profinet-plc-hmi.md)** | Profinet PLC/HMI Control & Purdue Model Levels 0-5 | `IE-3400`, `Workstation`, `HMI-PT`, `PLC-PT`, `LED ACTUATOR`, PROFINET | Mapped Levels 0-5 with RFC 1918 addressing (`192.168.1.10` / `192.168.1.5`); discovered & bound PLC at `1000 ms`; verified bidirectional HMI `START`/`STOP` actuation on Level 0 LED. |
| **[Lab 05](docs/lab05-iec61850-goose.md)** | IEC 61850 GOOSE Layer 2 Multicast & Subscriber Binding | `GoosePublisher`, `GooseSubscriber`, `010C.CD01.0001`, `FastEthernet0` | Verified zero IP/TCP (Layers 3-7 blank) at `delay(5000)` ms; proved BEFORE drop vs. AFTER accept (`"GOOSE subscriber receives data"`). |
| **[Lab 06](docs/lab06-iec61850-mms.md)** | IEC 61850 MMS (TCP Port 102) Supervisory Exchange | `MMSServer`, `MMSClient`, IP/TCP port `102` | Verified `data1=123.45` and `data2=234.56` over routable TCP `102`; documented PT sample quirk using public IP `1.1.1.1`. |
| **[Lab 07](docs/lab07-iec61850-sv.md)** | IEC 61850 Sampled Values (SV) Waveform Stream | `SvPublisher`, `SvSubscriber`, `010C.CD04.0001` | Confirmed continuous Layer 2 waveform streaming with zero IP/TCP headers (Layers 3-7 blank) accepted at `SvSubscriber`. |
| **[Lab 08](docs/lab08-ptp-ir8340.md)** | PTP IEEE 1588 Power Profile & BMCA Failover | `IR8340`, `IE-9320`, `BoundaryClock1/2`, `P2pTransparent1/2`, `OrdinaryClock` | Verified BMCA tiebreaker (`Priority1=128`, `Class=248`, `Priority2=128`, lowest Clock ID wins) and automatic failover to `BoundaryClock2` after link cut. |
| **[Lab 09](docs/lab09-rep-ie3400-ring.md)** | REP Segment 2 Ring Redundancy & Failover | `4x IE-3400` (`MLS-0/1/2/3`), REP Segment 2, `VLAN 10`/`VLAN 11` | Cut `MLS-1` to `MLS-3`; `MLS-0 Gig1/4` flipped `Alt -> Open` while `PC6` ping to `1.1.1.4` stayed `4/4`, `0%` loss, `0ms` avg. |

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

| Malicious-User Blocked | Good-User HTTP BEFORE Fix (Request Timeout) | Good-User HTTP AFTER Fix (Allowed) |
| :---: | :---: | :---: |
| ![Malicious-User Blocked](assets/isa3000-dmz/isa3000-malicious-user-blocked.png) | ![Good-User HTTP Before Fix](assets/isa3000-dmz/isa3000-good-user-timeout-before.png) | ![Good-User HTTP After Fix](assets/isa3000-dmz/isa3000-good-user-http-proof.png) |

Full write-up and all 11 proof screenshots: [`docs/lab02-isa3000-dmz-hardening.md`](docs/lab02-isa3000-dmz-hardening.md)

![ISA-3000 IT DMZ OT Topology](assets/isa3000-dmz/isa3000-topology.png)

![ISA-3000 ACL Hit Count Proof](assets/isa3000-dmz/isa3000-acl-hitcnt-proof.png)

### Lab 03: CyberObserver Automated OT Threat Detection & Containment
`PT-CyberObserver0` executes closed-loop automated response on a 6-device baseline (`ISR4331` `Router0`, two `2960-24TT` switches, `Admin`, `PC1`, `Server0`). When `Rogue` (`1.1.1.4`) connects to `Switch1`, the controller raises a live Dashboard threat alert, substitutes `<rogue_device>` into its pre-staged ACL template, pushes `Cyber_Observer_Mitigation_Acl` to `Router0` (`10 deny ip host 1.1.1.4 any`, `20 permit ip any any (319 match(es))`), and isolates `Rogue` with verified `4/4` (`100% loss`) containment.

| Live Dashboard Threat Alert | Auto-Pushed ACL on `Router0` | Rogue Blocked (`4/4` 100% Loss) |
| :---: | :---: | :---: |
| ![CyberObserver Dashboard Threat Alert](assets/cyberobserver/cyberobserver-dashboard-alert.png) | ![Router0 Auto-Pushed Mitigation ACL](assets/cyberobserver/cyberobserver-router-acl-before-after.png) | ![Rogue Ping Blocked 100 Percent Loss](assets/cyberobserver/cyberobserver-rogue-blocked-proof.png) |

Full write-up and all 8 proof screenshots: [`docs/lab03-cyberobserver-threat-mitigation.md`](docs/lab03-cyberobserver-threat-mitigation.md)

### Lab 04: Profinet PLC/HMI Control & Purdue Model Levels 0-5
Maps an industrial **PROFINET** control loop cleanly across the **Purdue Model (Levels 0-5)** using proper RFC 1918 addressing (`HMI-PT` `192.168.1.10/24`, `PLC-PT` `192.168.1.5/24`). Discovered both field nodes via `PT Industrial Automation App`, configured cyclic `1000 ms` updates bound to Controller IP `192.168.1.10`, and proved bidirectional HMI `START`/`STOP` actuation on the Level 0 process LED.

| HMI `START` Active (Actuator ON) | HMI `STOP` Active (Actuator OFF) |
| :---: | :---: |
| ![HMI START Active and Level 0 LED Glowing Green](assets/profinet-plc-hmi/profinet-hmi-actuator-on.png) | ![HMI STOP Active and Level 0 LED Turned Off](assets/profinet-plc-hmi/profinet-hmi-actuator-off.png) |

Full write-up and all 5 proof screenshots: [`docs/lab04-profinet-plc-hmi.md`](docs/lab04-profinet-plc-hmi.md)

### Lab 05: IEC 61850 GOOSE Layer 2 Multicast & Subscriber Verification
Validates **IEC 61850 GOOSE** multicast traffic (`010C.CD01.0001`) with blank Layers 3-7, `delay(5000)` ms interval, and `FastEthernet0` binding. Proves BEFORE drop (`"The device does not have a service that accepts this frame"`) vs. AFTER accept (`"GOOSE subscriber receives data"`).

| GOOSE Topology | BEFORE: Layer 2 Drop | AFTER: Layer 2 Accepted |
| :---: | :---: | :---: |
| ![GOOSE Topology](assets/goose/goose-01-topology.png) | ![GOOSE L2 Drop Before Binding](assets/goose/goose-04-subscriber-pdu-l2-drop.png) | ![GOOSE L2 Accepted After Binding](assets/goose/goose-07-subscriber-pdu-l2-accepted.png) |

Full write-up and all 7 proof screenshots: [`docs/lab05-iec61850-goose.md`](docs/lab05-iec61850-goose.md)

### Lab 06: IEC 61850 MMS (TCP Port 102) Supervisory Exchange
Documents **IEC 61850 MMS** over routable IP/TCP port `102` exchanging `data1=123.45` and `data2=234.56` (like a control-room clipboard compared to raw Layer 2 GOOSE/SV pulses). Notes the PT sample lab quirk using public IP `1.1.1.1` instead of RFC 1918 space.

![MMS Server to Client Topology](assets/mms/mms-01-topology.png)

Full write-up and all 3 proof screenshots: [`docs/lab06-iec61850-mms.md`](docs/lab06-iec61850-mms.md)

### Lab 07: IEC 61850 Sampled Values (SV) Waveform Stream
Verifies **IEC 61850 SV** continuous waveform streaming over Layer 2 multicast `010C.CD04.0001` with zero IP/TCP encapsulation (Layers 3-7 blank).

![SV Subscriber PDU Layer 2 Accepted](assets/sv/sv-02-subscriber-pdu-l2-accepted.png)

Full write-up and both proof screenshots: [`docs/lab07-iec61850-sv.md`](docs/lab07-iec61850-sv.md)

### Lab 08: PTP IEEE 1588 Power Profile & BMCA Failover (IR8340)
Demonstrates **PTP IEEE 1588 Power Profile** across `IR8340` (`OrdinaryClock`, `BoundaryClock1` `0x00:50:0F:FF:FE:6C:2B:00`, `BoundaryClock2` `0x00:60:70:FF:FE:6B:50:00`) and two `IE-9320` transparent clocks. Verified BMCA tiebreaker (`Priority1=128`, `Class=248`, `Priority2=128`, lowest Clock ID wins) and automatic failover to `BoundaryClock2` after cutting `BoundaryClock1` to `P2pTransparent2`.

| Baseline PTP Topology | Post-Cut Failover Proof (`OrdinaryClock`) |
| :---: | :---: |
| ![PTP Baseline Topology](assets/ptp-ir8340/ptp-01-topology-baseline.png) | ![OrdinaryClock Failover Proof](assets/ptp-ir8340/ptp-05-ordinaryclock-failover-proof.png) |

Full write-up and all 5 proof screenshots: [`docs/lab08-ptp-ir8340.md`](docs/lab08-ptp-ir8340.md)

### Lab 09: REP Segment 2 Ring Redundancy & Failover (4x IE-3400)
Validates **Cisco REP Segment 2** ring failover across four `IE-3400` switches (`MLS-0/1/2/3`, non-RFC 1918 quirk `VLAN 10` `1.1.1.x` / `VLAN 11` `2.1.1.x`). Cutting `MLS-1` to `MLS-3` flipped `MLS-0 Gig1/4` from `Alt -> Open` while `PC6` ping to `1.1.1.4` stayed `4/4`, `0%` loss, `0ms` avg.

| REP Baseline Ring Topology | Failover CLI (`Alt -> Open`) | `PC6` Post-Failover Ping (`4/4`, `0%` loss) |
| :---: | :---: | :---: |
| ![REP Baseline Ring Topology](assets/rep-ie3400-ring/rep-01-topology-baseline.png) | ![MLS-1 Failover REP Topology](assets/rep-ie3400-ring/rep-05-mls1-failover-topology.png) | ![PC6 Post-Failover Ping Proof](assets/rep-ie3400-ring/rep-06-pc6-ping-post-failover.png) |

Full write-up and all 7 proof screenshots: [`docs/lab09-rep-ie3400-ring.md`](docs/lab09-rep-ie3400-ring.md)

---

## Full Screenshot Evidence Gallery

<details><summary>Lab 01: All Data Historian & 6-Protocol OT Screenshots (7)</summary>

1. **Converged 6-protocol Data Historian topology** (`IE-9320`, `PLC_Collector`, `Data Historian0`, `Supervisory Workstation`, and all OT protocol nodes with green links).

![ot-historian-topology.png](assets/data-historian/ot-historian-topology.png)

2. **`Data Historian0` JavaScript ingestion routine** receiving CIP telemetry and inserting records into the historian database.

![ot-historian-ingest-script.png](assets/data-historian/ot-historian-ingest-script.png)

3. **`PLC_Collector` multi-protocol aggregation script** polling/subscribing across CIP, PROFINET, Modbus, OPC-UA, MMS, SV, and GOOSE.

![ot-plc-collector-6-protocol-script.png](assets/data-historian/ot-plc-collector-6-protocol-script.png)

4. **`CIPClient` live serial output** confirming active tag exchange (`onReceive={"tag_1":1,"tag_2":10} from 10.0.0.2`).

![ot-cip-client-live-output.png](assets/data-historian/ot-cip-client-live-output.png)

5. **`Supervisory Workstation` live time-series chart** rendering `GoosePublisher@amp_pos` substation telemetry.

![ot-supervisory-goose-chart.png](assets/data-historian/ot-supervisory-goose-chart.png)

6. **`Supervisory Workstation` live time-series chart** rendering `CIP@tag_1` factory automation telemetry.

![ot-supervisory-cip-chart.png](assets/data-historian/ot-supervisory-cip-chart.png)

7. **Hero dashboard rendering all 6 live OT protocol telemetry charts** (`CIP`, `Modbus`, `OPC-UA`, `GOOSE`, `SV`, and `MMS`) simultaneously.

![ot-historian-6-protocol-hero.png](assets/data-historian/ot-historian-6-protocol-hero.png)

</details>

<details><summary>Lab 02: All ISA-3000 Firewall Audit & Hardening Screenshots (11)</summary>

1. **Full `ISA-3000` IT / DMZ / OT segmentation topology** (`Outside1` level 0, `Inside1` level 50, `Inside2` level 100) with dual-zone `ASA4`/`ASA5`.

![isa3000-topology.png](assets/isa3000-dmz/isa3000-topology.png)

2. **Initial `ISA-3000-2C2F` interface status and running config** documenting security levels (`0`/`50`/`100`), static NAT mappings (`172.30.0.x` to `10.105.30.x`), and baseline `permit ip any any` ACLs.

![isa3000-baseline-config-and-nat.png](assets/isa3000-dmz/isa3000-baseline-config-and-nat.png)

3. **Initial `outside1_access_in` hardening** targeting DMZ real IPs (`172.30.0.11`, `172.30.0.14`) with explicit `deny ip any any` (`hitcnt=0`).

![isa3000-acl-before.png](assets/isa3000-dmz/isa3000-acl-before.png)

4. **`Malicious-User` Command Prompt** proving blocked ICMP to DMZ Modbus NAT (`10.105.30.100`, 100% loss) and OT Admin (`173.30.0.10`, destination unreachable).

![isa3000-malicious-user-blocked.png](assets/isa3000-dmz/isa3000-malicious-user-blocked.png)

5. **`Good-User` HTTP before fix** showing `Request Timeout` for `http://10.105.30.101` prior to return-route and pre-NAT ACL remediation.

![isa3000-good-user-timeout-before.png](assets/isa3000-dmz/isa3000-good-user-timeout-before.png)

6. **`VPN Server Outside` CLI** (`show ip interface brief` and `show ip route`) verifying `10.105.30.0/24` routes via `12.105.30.2` and diagnosing the ASA next-hop mismatch.

![isa3000-wan-router-route-check.png](assets/isa3000-dmz/isa3000-wan-router-route-check.png)

7. **ASA static route remediation** updating `outside1` next-hop for `11.105.30.0/24` and `13.105.30.0/24` from `11.105.30.1` to `12.105.30.1`.

![isa3000-route-fix.png](assets/isa3000-dmz/isa3000-route-fix.png)

8. **ASA `outside1_access_in` pre-NAT ACL update** permitting HTTP/HTTPS to mapped DMZ Web IP `10.105.30.101` ahead of `deny ip any any`.

![isa3000-pre-nat-acl-update.png](assets/isa3000-dmz/isa3000-pre-nat-acl-update.png)

9. **`Good-User` Web Browser post-fix proof** successfully loading `http://10.105.30.101` from the DMZ Web Server through `ISA-3000` NAT and ACL enforcement.

![isa3000-good-user-http-proof.png](assets/isa3000-dmz/isa3000-good-user-http-proof.png)

10. **Live `show access-list` verification** confirming `hitcnt=5` on `permit tcp any host 10.105.30.101 eq www` and `hitcnt=7` on `inside1_access_in`.

![isa3000-acl-hitcnt-proof.png](assets/isa3000-dmz/isa3000-acl-hitcnt-proof.png)

11. **Final ACL cleanup and startup save** removing stale real-IP rules, updating NAT-T to `udp eq 4500` on `10.105.30.104`, keeping `deny ip any any`, and saving via `write memory` (`2134 bytes copied [OK]`).

![isa3000-acl-cleanup-saved.png](assets/isa3000-dmz/isa3000-acl-cleanup-saved.png)

</details>

<details><summary>Lab 03: All CyberObserver Threat Mitigation Screenshots (8)</summary>

1. **Converged topology with `Rogue` connected** (instruction note cropped out to remove sample access values).

![cyberobserver-topology.png](assets/cyberobserver/cyberobserver-topology.png)

2. **CLI Credentials table** showing managed UUID binding for `Router0` with zero plaintext secrets exposed.

![cyberobserver-cli-credential.png](assets/cyberobserver/cyberobserver-cli-credential.png)

3. **Baseline device inventory** confirming 6 `Managed` devices prior to plugging in `Rogue`.

![cyberobserver-baseline-inventory.png](assets/cyberobserver/cyberobserver-baseline-inventory.png)

4. **Dynamic `<rogue_device>` mitigation playbook** attached to `Router0` (`Cyber_Observer_Mitigation_Acl`).

![cyberobserver-mitigation-playbook.png](assets/cyberobserver/cyberobserver-mitigation-playbook.png)

5. **Rogue device detected** in inventory (`1.1.1.4`, `Collection Status: Rogue`).

![cyberobserver-rogue-detected.png](assets/cyberobserver/cyberobserver-rogue-detected.png)

6. **Live Dashboard threat alert** (`Threat: A rogue device is detected in the network.`, `Source: 1.1.1.4`).

![cyberobserver-dashboard-alert.png](assets/cyberobserver/cyberobserver-dashboard-alert.png)

7. **`Router0` CLI before/after ACL proof** showing empty baseline followed by auto-pushed `Cyber_Observer_Mitigation_Acl` (`10 deny ip host 1.1.1.4 any`, `20 permit ip any any (319 match(es))`).

![cyberobserver-router-acl-before-after.png](assets/cyberobserver/cyberobserver-router-acl-before-after.png)

8. **Containment proof on `Rogue` Command Prompt** (`ping 2.1.1.2` -> `Destination host unreachable.`, 4/4 `100% loss`).

![cyberobserver-rogue-blocked-proof.png](assets/cyberobserver/cyberobserver-rogue-blocked-proof.png)

</details>

<details><summary>Lab 04: All Profinet PLC/HMI Screenshots (5)</summary>

1. **Purdue Model Levels 0-5 topology** with converged green links across `IE-3400`, `Workstation`, `HMI-PT`, `PLC-PT`, and `LED ACTUATOR`.

![profinet-purdue-topology.png](assets/profinet-plc-hmi/profinet-purdue-topology.png)

2. **`PT Industrial Automation App` device discovery** showing `HMI` (`192.168.1.10`) and `PLC` (`192.168.1.5`) at initial `Frequency -1`.

![profinet-device-discovery.png](assets/profinet-plc-hmi/profinet-device-discovery.png)

3. **PLC configured** with cyclic `Frequency` `1000` ms, `Controller IP` `192.168.1.10`, and `GSD: None`.

![profinet-plc-configured.png](assets/profinet-plc-hmi/profinet-plc-configured.png)

4. **HMI `START` active** with both `ACTUATOR STATUS` and the Level 0 `LED ACTUATOR` glowing green.

![profinet-hmi-actuator-on.png](assets/profinet-plc-hmi/profinet-hmi-actuator-on.png)

5. **HMI `STOP` active** with both `ACTUATOR STATUS` and the Level 0 `LED ACTUATOR` turned back off.

![profinet-hmi-actuator-off.png](assets/profinet-plc-hmi/profinet-hmi-actuator-off.png)

</details>

<details><summary>Lab 05: All IEC 61850 GOOSE Screenshots (7)</summary>

1. **GOOSE topology** (`GoosePublisher` to `GooseSubscriber` with lab instructions).

![goose-01-topology.png](assets/goose/goose-01-topology.png)

2. **`GoosePublisher` `main.js` script** bound to `FastEthernet0` (`delay(5000)` ms).

![goose-02-publisher-script.png](assets/goose/goose-02-publisher-script.png)

3. **`GooseSubscriber` PDU Layer 1** receiving multicast `010C.CD01.0001`.

![goose-03-subscriber-pdu-l1.png](assets/goose/goose-03-subscriber-pdu-l1.png)

4. **BEFORE drop proof** (`"The device does not have a service that accepts this frame"`).

![goose-04-subscriber-pdu-l2-drop.png](assets/goose/goose-04-subscriber-pdu-l2-drop.png)

5. **`GooseSubscriber` `main.js` script** binding listener to `FastEthernet0`.

![goose-05-subscriber-script.png](assets/goose/goose-05-subscriber-script.png)

6. **Accepted PDU envelope** at `GooseSubscriber`.

![goose-06-subscriber-envelope-accepted.png](assets/goose/goose-06-subscriber-envelope-accepted.png)

7. **AFTER accept proof** (`"GOOSE subscriber receives data"`, Layers 3-7 blank).

![goose-07-subscriber-pdu-l2-accepted.png](assets/goose/goose-07-subscriber-pdu-l2-accepted.png)

</details>

<details><summary>Lab 06: All IEC 61850 MMS Screenshots (3)</summary>

1. **MMS topology** (`MMSServer` to `MMSClient` over TCP port `102`).

![mms-01-topology.png](assets/mms/mms-01-topology.png)

2. **`MMSServer` `main.js` script** serving `data1=123.45` and `data2=234.56`.

![mms-02-server-script.png](assets/mms/mms-02-server-script.png)

3. **`MMSClient` `main.js` script** connecting to `1.1.1.1` (non-RFC 1918 PT sample quirk).

![mms-03-client-script.png](assets/mms/mms-03-client-script.png)

</details>

<details><summary>Lab 07: All IEC 61850 SV Screenshots (2)</summary>

1. **SV topology** (`SvPublisher` to `SvSubscriber`).

![sv-01-topology.png](assets/sv/sv-01-topology.png)

2. **`SvSubscriber` PDU Layer 2 accepted** (multicast `010C.CD04.0001`, Layers 3-7 blank).

![sv-02-subscriber-pdu-l2-accepted.png](assets/sv/sv-02-subscriber-pdu-l2-accepted.png)

</details>

<details><summary>Lab 08: All PTP IEEE 1588 IR8340 Screenshots (5)</summary>

1. **PTP baseline topology** (`OrdinaryClock`, `P2pTransparent1/2`, `BoundaryClock1/2`).

![ptp-01-topology-baseline.png](assets/ptp-ir8340/ptp-01-topology-baseline.png)

2. **`BoundaryClock1` grandmaster dataset** (`0x00:50:0F:FF:FE:6C:2B:00`, `Priority1=128`, `Class=248`, `Priority2=128`).

![ptp-02-boundaryclock1-grandmaster.png](assets/ptp-ir8340/ptp-02-boundaryclock1-grandmaster.png)

3. **`BoundaryClock2` synced to `BoundaryClock1`** prior to fault injection.

![ptp-03-boundaryclock2-synced.png](assets/ptp-ir8340/ptp-03-boundaryclock2-synced.png)

4. **PTP failover topology** with `BoundaryClock1` to `P2pTransparent2` cable cut.

![ptp-04-topology-failover.png](assets/ptp-ir8340/ptp-04-topology-failover.png)

5. **`OrdinaryClock` failover proof** locked onto `BoundaryClock2` (`0x00:60:70:FF:FE:6B:50:00`).

![ptp-05-ordinaryclock-failover-proof.png](assets/ptp-ir8340/ptp-05-ordinaryclock-failover-proof.png)

</details>

<details><summary>Lab 09: All REP Segment 2 IE-3400 Ring Screenshots (7)</summary>

1. **Baseline `4x IE-3400` ring topology** across `VLAN 10` (`1.1.1.x`) and `VLAN 11` (`2.1.1.x`).

![rep-01-topology-baseline.png](assets/rep-ie3400-ring/rep-01-topology-baseline.png)

2. **`MLS-1` baseline `show rep topology`** (`MLS-1 Gig1/3` `Sec`, `Gig1/4` `Pri`, `MLS-0 Gig1/4` `Alt`).

![rep-02-mls1-rep-topology-baseline.png](assets/rep-ie3400-ring/rep-02-mls1-rep-topology-baseline.png)

3. **`MLS-1` topology and baseline ping** to `1.1.1.4`.

![rep-03-mls1-topology-and-ping.png](assets/rep-ie3400-ring/rep-03-mls1-topology-and-ping.png)

4. **`PC6` baseline ping proof** (`4/4`, `0%` loss, `0ms` avg).

![rep-04-pc6-ping-baseline.png](assets/rep-ie3400-ring/rep-04-pc6-ping-baseline.png)

5. **`MLS-1` failover topology** showing `MLS-0 Gig1/4` flipped `Alt -> Open`.

![rep-05-mls1-failover-topology.png](assets/rep-ie3400-ring/rep-05-mls1-failover-topology.png)

6. **`PC6` post-failover ping proof** (`4/4`, `0%` loss, `0ms` avg).

![rep-06-pc6-ping-post-failover.png](assets/rep-ie3400-ring/rep-06-pc6-ping-post-failover.png)

7. **Post-cut ring topology** with `MLS-1` to `MLS-3` link disconnected.

![rep-07-topology-link-cut.png](assets/rep-ie3400-ring/rep-07-topology-link-cut.png)

</details>

---

## Roadmap

### Phase 1 & Phase 2 (Completed)
- **Lab 01:** Data Historian & 6-Protocol OT Telemetry ([Completed](docs/lab01-data-historian.md)).
- **Lab 02:** ISA-3000 Industrial Firewall Audit, Debugging & Hardening ([Completed](docs/lab02-isa3000-dmz-hardening.md)).
- **Lab 03:** CyberObserver Automated OT Threat Detection & Containment ([Completed](docs/lab03-cyberobserver-threat-mitigation.md)).
- **Lab 04:** Profinet PLC/HMI Control & Purdue Model Levels 0-5 ([Completed](docs/lab04-profinet-plc-hmi.md)).

### Phase 3 (Completed)
- **Lab 05:** IEC 61850 GOOSE Layer 2 Multicast & Subscriber Verification ([Completed](docs/lab05-iec61850-goose.md)).
- **Lab 06:** IEC 61850 MMS (TCP Port 102) Supervisory Exchange ([Completed](docs/lab06-iec61850-mms.md)).
- **Lab 07:** IEC 61850 Sampled Values (SV) Waveform Stream ([Completed](docs/lab07-iec61850-sv.md)).
- **Lab 08:** PTP IEEE 1588 Power Profile & BMCA Failover (IR8340) ([Completed](docs/lab08-ptp-ir8340.md)).
- **Lab 09:** REP Segment 2 Ring Redundancy & Failover (4x IE-3400) ([Completed](docs/lab09-rep-ie3400-ring.md)).

### Future Ideas
- **Dual-LAN PRP Zero-Recovery Failover:** Parallel Redundancy Protocol testing on substation hardware profiles.
- **Ladder Logic Safety Interlocks:** Fail-safe high-level cutoff rungs verified alongside physical Layer-1 emergency stops.

---

## Repository Structure

```text
OT-ICS-Cybersecurity-Labs-PT92/
  .gitignore
  README.md
  docs/
    lab01-data-historian.md
    lab02-isa3000-dmz-hardening.md
    lab03-cyberobserver-threat-mitigation.md
    lab04-profinet-plc-hmi.md
    lab05-iec61850-goose.md
    lab06-iec61850-mms.md
    lab07-iec61850-sv.md
    lab08-ptp-ir8340.md
    lab09-rep-ie3400-ring.md
  assets/
    data-historian/          (7 metadata-stripped PNGs)
    isa3000-dmz/             (11 metadata-stripped PNGs)
    cyberobserver/           (8 metadata-stripped PNGs)
    profinet-plc-hmi/        (5 metadata-stripped PNGs)
    goose/                   (7 metadata-stripped PNGs)
    mms/                     (3 metadata-stripped PNGs)
    sv/                      (2 metadata-stripped PNGs)
    ptp-ir8340/              (5 metadata-stripped PNGs)
    rep-ie3400-ring/         (7 metadata-stripped PNGs - 55 total)
```
