# Relevant Use-Case Validation Scenarios

> Concise engineering reference kept in sync with **Chapter 4 (Proposed Solution)** and **Chapter 6 (Validation)** of `thesis/`.

---

## 1. Validation Methodology
* **Framing:** Use **relevant use-case scenarios** (aligned with FAISER) rather than claiming "standardized scenarios."
* **Comparative Design (SATERA Terminology):** Every scenario contrasts **nominal** (ideal clear-sky / stable reference) operation against **non-nominal** (degraded channel, interference, dynamic ISL churn, or injected faults) operation.
* **Statistical Rigor:** Execute each scenario across a minimum number of independent simulation runs (varying random seeds / orbital epochs) to report mean values and confidence intervals.
* **Payload Modes:**
  * **Transparent (Bent-Pipe):** Used in single-hop 3GPP calibration (Scenario 1).
  * **Regenerative (On-Board IP Forwarding):** Used in multi-hop ISL routing and resilience tests (Scenarios 3 & 4).

---

## 2. Scenario Matrix

| Scenario | Topology & Payload Mode | Nominal Baseline | Non-Nominal Condition | Primary Metrics | Mapped Reqs. |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **S1: Direct Sat-to-Earth Pass** *(Earth Observation)* | 1 LEO Sat $\rightarrow$ 1 Ground Station *(Transparent)* | Clear-sky 3GPP TR 38.821 baseline (FSPL + atmospheric gases) | Ka-band ($20/30\text{ GHz}$) Doppler + weather/rain fade or simplified attenuation profile | Coupling loss, SNR/CNR, path loss, slant-range propagation delay | R1, R2 |
| **S2: Multi-Beam Interference** | 1–2 LEO Sats $\rightarrow$ Ground VSATs across 2–4 configurable beams | Distinct per-beam frequencies (**FRF = 3**) | Shared-band reuse (**FRF = 1**) across adjacent hexagonal Bessel beams | Geometry SIR/SINR, co-channel interference, beam-edge throughput | R2, R5 |
| **S3: Maritime Multi-Hop ISL Relay** | Remote Ship (ocean, no terrestrial coverage) $\rightarrow$ LEO $\rightarrow$ ISL Mesh $\rightarrow$ Ground Gateway *(Regenerative)* | Ideal/static ISL mesh with stable link capacity | Dynamic orbital LoS teardowns, Earth occlusion, and event-driven rerouting | E2E latency, hop count, PDR, **TTL packet drops**, ISL link duration, route-change frequency | R1, R3, R4 |
| **S4: Integrated Fault Injection** *(FAISER Resilience)* | End-to-end Maritime/Remote SAGIN flow *(Regenerative)* | Nominal E2E operation across full constellation + gateways | **Binary outages** (satellite or ground gateway failure) + **gradual degradation** (e.g., 25% link capacity drop) | Service continuity, rerouting convergence time, PDR, detour latency | R1–R5 |

---

## 3. Scenario-Specific Notes & Acceptance Criteria

### S1 — Direct Sat-to-Earth Pass (PHY Calibration)
* **Goal:** Prove physical-layer and astrodynamics fidelity before introducing multi-hop networking.
* **Oracle:** Nominal coupling loss, propagation delay ($\le 25.77\text{ ms}$ transparent RTD at $600\text{ km}$, $10^\circ$ elevation), and Doppler ($\le 24\text{ ppm}$ at $600\text{ km}$) must match **3GPP TR 38.821** Tables 4.2-2 and 6.1.3.3-1.

### S2 — Multi-Beam Interference
* **Goal:** Validate configurable hexagonal UV-plane Bessel antenna patterns and co-channel interference separation.
* **Flexibility:** Beam count (default 2–4 in V1) and per-beam carrier frequencies are passed as user-configurable `ns-3` attributes.

### S3 — Maritime Multi-Hop ISL Relay
* **Goal:** Validate dynamic ISL creation/teardown and callback-driven multi-hop IP forwarding without AODV flooding or static snapshots.
* **TTL Enforcement:** Regenerative satellites decrement the IPv4 TTL on each hop; packets exceeding the hop limit during transient routing loops or long detours are logged as **TTL drops**.

### S4 — Integrated Fault Injection (FAISER Underlay Test)
* **Goal:** Demonstrate that the `ntn-leo` module provides a resilient, controllable underlay for future FAISER AI orchestration and Edge-in-the-Sky experiments.
* **Fault Types:** Triggered via the `IslPhyInterface` and node/gateway fault hooks—testing both abrupt **binary failures** (link/node down) and **gradual degradation** (e.g., 25% capacity reduction or elevated packet-drop probability).