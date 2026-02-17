# Results: Black Hole Router Attack & Mitigation

## Executive Summary

 Implemented a **Black Hole Router (BHR)** attack on Node 5 of a 4x4 Network-on-Chip (NoC) mesh and a corresponding **Dynamic Avoidance** defense. The mitigation successfully restored network throughput from near-collapse back to nominal levels.

## Experimental Data

*Comparison of Attack Phase (No Defense) vs. Mitigation Phase (DyXY Rerouting) at 0.2 flits/cycle injection rate.*

| Metric | Attack Phase | Mitigation Phase | Improvement |
| --- | --- | --- | --- |
| **Packet Loss** | **~15.8%** (Critical) | **~1.02%** (negligible) | **94% Reduction** |
| **Throughput** | ~84% of Injection | ~99% of Injection | **Full Recovery** |
| **Network Status** | Unstable (DoS) | Functional | **Stabilized** |

## Key Findings

1. **Attack Impact:** The Trojan at Router 5 successfully caused a Denial-of-Service (DoS), creating a "sinkhole" that disproportionately starved neighboring nodes (e.g., Node 1 acceptance dropped to **0.10** vs. 0.16 avg).
2. **Mitigation Success:** The avoidance algorithm effectively identified the packet loss and steered traffic around the malicious node.
3. **Trade-off:** While throughput was restored, rerouting traffic caused localized congestion on alternative paths. This resulted in a latency spike for a small fraction (<1%) of packets ("Head-of-Line Blocking"), but the vast majority were delivered successfully at low latency (**~20 cycles**).

**Conclusion:** The proposed defense effectively neutralizes the Black Hole attack without requiring complex hardware changes.

## Limitations & Future Work

### 1. The "Oracle" Assumption

To isolate the mitigation logic, this simulation used a simplified **Oracle Detection Mechanism**. We assumed the network instantaneously identifies Router 5 as malicious once a global drop threshold is met, rather than having neighbors independently discover it.

### 2. Next Steps: Distributed Detection

To remove this global assumption and fully implement the research paper, the next phase will introduce **Dynamic Score-Based Localization**:

* **Local Monitoring:** Routers will track missing acknowledgments from neighbors to build a local "Suspicion Score."
* **Consensus:** Neighbors will exchange these scores to verify the threat.
* **Autonomous Isolation:** Individual routers will mark specific ports as "Blocked" in their routing tables, transitioning the system from a global alarm to a distributed immune response.