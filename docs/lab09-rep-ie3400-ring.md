# Lab 09: REP Segment 2 Ring Redundancy & Failover (4x IE-3400)

**Environment:** Cisco Packet Tracer 9.2.0 (December 2026 release) | **Back to:** [Repository Overview](../README.md)

> **Binary & Credential Policy:** No `.pkt` or `.pka` project binaries, real credentials, or lab secrets are committed to this repository.

---

## 1. Objective & Ring Summary

This lab validates **Cisco Resilient Ethernet Protocol (REP) Segment 2** ring redundancy and failover across four `IE-3400` switches (`MLS-0`, `MLS-1`, `MLS-2`, `MLS-3`) in Cisco Packet Tracer 9.2.0 (`rep_four_devices_ie3400_ring_topology.pkt`). Think of the ring as a **beltway with a drawbridge**: one port stays raised (`Alt`, blocked) to stop Layer 2 loops, and drops (`Alt -> Open`) immediately when another ring segment fails.

| Parameter | Verified Lab Value |
| :--- | :--- |
| **Protocol** | Cisco REP Segment 2 |
| **Ring Switches** | `4x IE-3400` (`MLS-0`, `MLS-1`, `MLS-2`, `MLS-3`) |
| **Addressing Quirk** | Non-RFC 1918 sample lab ranges: `VLAN 10` (`1.1.1.x`) and `VLAN 11` (`2.1.1.x`) |
| **Baseline Port States** | `MLS-0 Gig1/4`: `Alt` (blocked); `MLS-1 Gig1/3`: `Sec`; `MLS-1 Gig1/4`: `Pri` |
| **Fault Injection** | Link cut between `MLS-1` and `MLS-3` |
| **Post-Failover Proof** | `MLS-0 Gig1/4` flipped `Alt -> Open`; `PC6` ping to `1.1.1.4` stayed `4/4`, `0%` loss, `0ms` avg |

---

## 2. Step-by-Step Verification

### Step 1: Baseline 4-Switch REP Ring Topology
Converged `4x IE-3400` ring topology (`MLS-0`, `MLS-1`, `MLS-2`, `MLS-3`) carrying `VLAN 10` (`1.1.1.x`) and `VLAN 11` (`2.1.1.x`).

![IE-3400 4-Switch REP Segment 2 Baseline Topology](../assets/rep-ie3400-ring/rep-01-topology-baseline.png)

### Step 2: `MLS-1` Baseline `show rep topology`
`MLS-1` confirms Segment 2 port roles: `MLS-1 Gig1/3` (`Sec`), `MLS-1 Gig1/4` (`Pri`), and `MLS-0 Gig1/4` (`Alt`, blocked).

![MLS-1 Baseline show rep topology](../assets/rep-ie3400-ring/rep-02-mls1-rep-topology-baseline.png)

### Step 3: `MLS-1` Topology View & Switch Ping Check
Combined view confirming Segment 2 topology status alongside baseline ping reachability to `1.1.1.4`.

![MLS-1 Topology and Switch Ping to 1.1.1.4](../assets/rep-ie3400-ring/rep-03-mls1-topology-and-ping.png)

### Step 4: `PC6` Baseline Ping Proof
`PC6` pings `1.1.1.4` prior to fault injection with `4/4` replies, `0%` loss, and `0ms` avg.

![PC6 Baseline Ping to 1.1.1.4](../assets/rep-ie3400-ring/rep-04-pc6-ping-baseline.png)

### Step 5: `MLS-1` Failover Topology After Link Cut
After cutting the link between `MLS-1` and `MLS-3`, `MLS-1` reports `Gig1/3` down and `MLS-0 Gig1/4` transitions from `Alt -> Open`.

![MLS-1 Failover REP Topology](../assets/rep-ie3400-ring/rep-05-mls1-failover-topology.png)

### Step 6: `PC6` Post-Failover Ping Proof
`PC6` ping to `1.1.1.4` remains `4/4` replies, `0%` loss, and `0ms` avg after ring convergence.

![PC6 Post-Failover Ping Proof](../assets/rep-ie3400-ring/rep-06-pc6-ping-post-failover.png)

### Step 7: Post-Cut Topology Overview
Final ring topology showing the disconnected `MLS-1` to `MLS-3` trunk and reconverged alternate path across `MLS-0`.

![REP Ring Topology with MLS-1 to MLS-3 Link Cut](../assets/rep-ie3400-ring/rep-07-topology-link-cut.png)

---

## 3. Key Defensive Takeaways

- **Layer 2 Ring Control Plane Exposure:** REP operates directly on Layer 2 switch trunks; unauthorized physical insertion or trunk tampering can disrupt loop prevention across the entire ring.
- **Production Addressing Hygiene:** Replace sample non-RFC 1918 ranges (`VLAN 10` `1.1.1.x`, `VLAN 11` `2.1.1.x`) with proper RFC 1918 subnets, physically lock ring cabinets, and shut down unused switch ports.
