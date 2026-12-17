# System Requirements Specification (`ntn-leo` for `ns-3`)

> Concise engineering reference kept in sync with **Chapter 3 (Problem Statement and Requirements)** of `thesis/`.

---

## 1. Functional Requirements (R1–R5)

### R1 — Dynamic Astrodynamics & Orbital Mobility
* **R1.1 (TLE Ingestion):** Ingest real Two-Line Element (TLE) sets (e.g., CelesTrak) in standard two-line format.
* **R1.2 (Orbital Propagation):** Propagate satellite orbits via SGP4 (Skyfield) to obtain time-indexed positions and velocities in **Earth-Centered Earth-Fixed (ECEF)** coordinates.
* **R1.3 (`ns-3` Mobility Integration):** Feed propagated ECEF trajectories into a native `ns-3` `MobilityModel` (via fast C++ kinematic interpolation) to replace static mobility traces.
* **R1.4 (Curved-Earth Visibility):** Dynamically evaluate satellite-to-ground visibility at every instant using spherical/ellipsoidal Earth geometry and a configurable minimum elevation angle (default $\ge 10^\circ$, per 3GPP TR 38.821).

### R2 — Dual-Mode Ka-Band Physical Channel (3GPP-Aligned)
* **R2.1 (Ka-Band Operation):** Operate in Ka-band for both downlink ($20\text{ GHz}$) and uplink ($30\text{ GHz}$).
* **R2.2 (3GPP Loss Components):** Implement the core large-scale propagation losses defined in 3GPP TR 38.811 / TR 38.821: Free-Space Path Loss (FSPL), atmospheric gas absorption, shadowing, and scintillation.
* **R2.3 (Non-Nominal / Weather Degradation):** Support a **non-nominal** mode where link attenuation varies with meteorological conditions (rain fade, clouds, gases via Copernicus profiles or simplified percentage degradation parameters) and instantaneous elevation angle.
* **R2.4 (Nominal Clear-Sky Baseline):** Provide a **nominal** clear-sky mode reproducing the 3GPP TR 38.821 reference baseline for direct calibration.
* **R2.5 (Dynamic Propagation Delay):** Compute geometric slant-range propagation delay continuously as satellites move.
* **R2.6 (Doppler Shift):** Compute real-time Doppler shift from the relative velocity vector between communicating nodes.

### R3 — Dynamic Inter-Satellite Links (ISL)
* **R3.1 (Technology-Agnostic Interface):** Isolate RF vs. optical ISL physical-layer details behind an abstract, **extensible interface** (`IslPhyInterface`) so the core link manager does not hardcode a single PHY technology.
* **R3.2 (Dynamic Link Management):** Automatically establish and tear down intra-plane and inter-plane ISLs based on maximum range, mutual Line-of-Sight (LoS), and Earth occlusion derived from orbital propagation.
* **R3.3 (ISL Delay & Doppler):** Dynamically compute Euclidean propagation delay and inter-satellite Doppler shift for each active ISL.
* **R3.4 (Configurable Capacity, Availability & Faults):** Expose configurable capacity, availability, and fault-injection hooks (binary link outages and gradual capacity degradation) per ISL.

### R4 — Multi-Hop Mesh Routing & Telemetry
* **R4.1 (Event-Driven Topology Maintenance):** Maintain an up-to-date ISL neighbor/topology graph via event callbacks (`OnLinkUp` / `OnLinkDown`), avoiding static pre-computed snapshots and reactive flooding protocols (e.g., AODV).
* **R4.2 (Dynamic Multi-Hop Forwarding):** Forward IP traffic across multiple regenerative satellites (enforcing IP **TTL** decrements) and recalculate routes automatically upon ISL creation or teardown.
* **R4.3 (End-to-End Delay Aggregation):** Accurately accumulate end-to-end latency across service link, multi-hop ISLs, and feeder link.
* **R4.4 (Telemetry & Metrics Export):** Log and export end-to-end latency, hop count, Packet Delivery Ratio (PDR), **TTL packet drops**, ISL link duration, and route-change frequency.

### R5 — Configurable Multi-Beam Antennas
* **R5.1 (3GPP Aperture Pattern):** Model satellite antenna gain per beam using the 3GPP TR 38.811 circular-aperture **Bessel** radiation pattern.
* **R5.2 (Configurable Hexagonal Multi-Beam Layout):** Support a hexagonal UV-plane multi-beam layout with **user-configurable beam counts and per-beam frequencies** (e.g., 2–4 beams in V1; FRF=1 vs. FRF=3; active frequency hopping out of scope).
* **R5.3 (Directional Ground Terminal):** Model a directional Ka-band VSAT terminal with ideal beam tracking (per 3GPP TR 38.821 Table 6.1.1.1-3).
* **R5.4 (Calibration Validation):** Produce coupling loss and geometry SIR/SINR outputs comparable against 3GPP TR 38.821 calibration benchmarks.

---

## 2. Non-Functional Requirements (NFR1–NFR4)

| ID | Category | Specification |
| :--- | :--- | :--- |
| **NFR1** | **Modularity & Extensibility** | Implemented as a self-contained `ns-3` `contrib/` module with zero core `ns-3` edits. Complex/future layers (RF/optical ISL PHY, FAISER AI orchestration) are isolated behind clean C++ extensible interfaces. |
| **NFR2** | **3GPP Standard Compliance** | Physical-layer budgets, reference parameters, and clear-sky calibration outputs must align with 3GPP TR 38.811 and TR 38.821 (Release 16/17/18/19 baselines). |
| **NFR3** | **Constellation Scalability** | Decouple deterministic SGP4 propagation from the DES hot path (startup pipeline + $O(1)$ C++ interpolation) and avoid broadcast routing storms so multi-plane LEO scenarios execute within practical CPU/RAM limits. |
| **NFR4** | **Reproducibility & Packaging** | Open-source, Linux-native, and packaged in a reproducible **containerized environment (Docker)** pinning `ns-3`, C++ toolchain, Python/Skyfield versions, and cached TLE/weather snapshots. |

---

## 3. Out of Scope (V1 Boundary)
* Full 5G NR upper-layer signaling (RRC, HARQ feedback loops, MAC scheduling).
* AI/RL resource orchestration and Edge-in-the-Sky task offloading (handled by higher FAISER work packages).
* Full 19-beam wrap-around, active frequency hopping, and dynamic phased-array beam scanning.
* Building a meteorological simulation engine from scratch.