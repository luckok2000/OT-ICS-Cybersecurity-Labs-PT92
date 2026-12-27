# Lab 08: PTP IEEE 1588 Power Profile & BMCA Failover (IR8340)

**Environment:** Cisco Packet Tracer 9.2.0 (December 2026 release) | **Back to:** [Repository Overview](../README.md)

> **Binary & Credential Policy:** No `.pkt` or `.pka` project binaries, real credentials, or lab secrets are committed to this repository.

---

## 1. Objective & Clock Topology Summary

This lab verifies **Precision Time Protocol (PTP IEEE 1588 Power Profile)** clock election and automatic failover across `IR8340` and `IE-9320` industrial hardware in Cisco Packet Tracer 9.2.0 (`ptp_IR8340.pkt`). Think of the grandmaster clock as a **substation lighthouse**: every downstream clock locks onto the single best beacon chosen by the Best Master Clock Algorithm (BMCA), and automatically pivots to the standby lighthouse if the primary path drops.

| Device / Role | Verified Clock ID / Attribute |
| :--- | :--- |
| **`OrdinaryClock` (`IR8340`)** | Downstream timing endpoint verifying failover target |
| **`BoundaryClock1` (`IR8340`)** | `0x00:50:0F:FF:FE:6C:2B:00` (initial winning Grandmaster - lowest Clock ID) |
| **`BoundaryClock2` (`IR8340`)** | `0x00:60:70:FF:FE:6B:50:00` (standby failover Grandmaster) |
| **Transparent Clocks (2x `IE-9320`)** | `P2pTransparent1` and `P2pTransparent2` forwarding PTP timing |
| **BMCA Tiebreaker** | `Priority1=128`, `Class=248`, `Priority2=128` -> lowest Clock ID wins |
| **Failover Trigger** | Cable cut between `BoundaryClock1` and `P2pTransparent2` -> automatic failover to `BoundaryClock2` |

---

## 2. Step-by-Step Verification

### Step 1: Baseline PTP Topology
Full Power Profile topology connecting `OrdinaryClock`, `P2pTransparent1`, `P2pTransparent2`, `BoundaryClock1`, and `BoundaryClock2`.

![PTP IR8340 Baseline Topology](../assets/ptp-ir8340/ptp-01-topology-baseline.png)

### Step 2: `BoundaryClock1` Grandmaster Verification
Running `show ptp clock dataset parent` on `BoundaryClock1` confirms Power Profile parameters (`Priority1=128`, `Class=248`, `Priority2=128`) and its winning Clock ID `0x00:50:0F:FF:FE:6C:2B:00`.

![BoundaryClock1 Grandmaster Parent Dataset](../assets/ptp-ir8340/ptp-02-boundaryclock1-grandmaster.png)

### Step 3: `BoundaryClock2` Synced to `BoundaryClock1`
Running `show ptp clock dataset parent` on `BoundaryClock2` (`0x00:60:70:FF:FE:6B:50:00`) confirms it initially synchronizes to `BoundaryClock1` because `BoundaryClock1` holds the lower Clock ID.

![BoundaryClock2 Synced to BoundaryClock1](../assets/ptp-ir8340/ptp-03-boundaryclock2-synced.png)

### Step 4: Failover Fault Injection (Link Cut)
Disconnecting the cable between `BoundaryClock1` and `P2pTransparent2` simulates a primary timing-path failure.

![PTP Failover Topology with Link Cut](../assets/ptp-ir8340/ptp-04-topology-failover.png)

### Step 5: Automatic Failover Proof (`OrdinaryClock` CLI)
Running `show ptp clock dataset parent` on `OrdinaryClock` confirms automatic failover to `BoundaryClock2` (`0x00:60:70:FF:FE:6B:50:00`).

![OrdinaryClock Failover to BoundaryClock2](../assets/ptp-ir8340/ptp-05-ordinaryclock-failover-proof.png)

---

## 3. Key Defensive Takeaways

- **Layer 2 Timing Plane Exposure:** PTP announcements propagate across the local Layer 2 domain, meaning a rogue endpoint advertising a lower `Priority1` could disrupt BMCA master selection.
- **Hardening Controls:** Restrict PTP grandmaster roles on access ports, disable unused interfaces, enforce physical cabinet security, and monitor parent Clock ID changes inside OT logs.
