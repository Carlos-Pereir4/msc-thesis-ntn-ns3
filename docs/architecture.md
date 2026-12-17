# System Architecture Specification (`ntn-leo` for `ns-3`)

> Concise engineering reference kept in sync with **Chapter 4 (Proposed Solution)** of `thesis/`.

---

## 1. Architectural Principles

* **Self-Contained `contrib/` Module:** Implemented entirely under `ns-3-dev/contrib/ntn-leo/` with **zero edits to `ns-3` core**. Preserves native compatibility with IP/UDP/TCP, terrestrial models, and Docker packaging (NFR1, NFR4).
* **Native `ns-3` Patterns:** Extends standard `ns-3` C++ base classes using `TypeId` attributes, object aggregation (`GetObject<T>()`), and event callbacks.
* **Decoupled Astrodynamics (Fast DES Hot Path):** Deterministic SGP4 orbital propagation runs once at startup via Python (**Skyfield**), writing ECEF position/velocity tables into C++ memory for $O(1)$ kinematic interpolation during `Simulator::Run()` (NFR3). Avoids the `pybind11`/`cppyy` interpreter conflict.
* **Extensible Interfaces (Pluggable V1 Stubs):** Out-of-scope or technology-specific layers (RF vs. optical ISL PHY impairments, FAISER AI orchestration) are isolated behind abstract C++ interfaces so V1 remains bounded while supporting future extensions.
* **Dual Payload Modes:**
  * **Transparent (Bent-Pipe):** Used for single-hop 3GPP physical-layer calibration (Scenario S1).
  * **Regenerative (On-Board IP Forwarding):** Mandatory for multi-hop ISL routing and IPv4 **TTL** enforcement (Scenarios S3 & S4).

---

## 2. High-Level Component Diagram

```text
+-----------------------------------------------------------------------+
|  Startup Pipeline (Python / Skyfield)                                 |
|  CelesTrak TLEs --> SGP4 --> TEME -> ECEF (x,y,z, vx,vy,vz)           |
+-----------------------------------+-----------------------------------+
                                    | Binary / CSV Ephemeris Table
                                    v
+=======================================================================+
|  ns-3 contrib/ntn-leo Module (Pure C++ Runtime)                       |
|                                                                       |
|  [1. Orbital Mobility (R1)]                                           |
|   OrbitProvider --> NtnSgp4MobilityModel                              |
|   (O(1) ECEF interpolation + curved-Earth >= 10 deg elevation)        |
|        |                        |                         |           |
|        v                        v                         v           |
|  [2. Dual-Mode PHY (R2)]  [5. Multi-Beam (R5)]     [3. ISL Manager]   |
|   NtnPropagationLoss       NtnBesselAntenna         (R3: LoS, range,  |
|   NtnPropagationDelay      (Hex UV, 2-4 beams,       Earth occlusion) |
|   (Nominal vs Non-Nominal   VSAT ground model)            |           |
|    Ka-band + Doppler)                                     v           |
|                                                    [IslPhyInterface]  |
|                                                    (Extensible V1     |
|                                                     stub + Faults)    |
|                                                           |           |
|                                      OnLinkUp/OnLinkDown  v           |
|                                               [4. Mesh Routing (R4)]  |
|                                                NtnRoutingProtocol     |
|                                                (Event-driven IPv4,    |
|                                                 TTL, Telemetry)       |
|                                                           ^           |
|                                                           | Hook      |
|                                                [FAISER AI Interface]  |
|                                                (Extensible / Future)  |
+=======================================================================+
```

---

## 3. Component-to-`ns-3` Mapping (R1–R5)

| Component | Mapped Req. | Native `ns-3` Base Class | V1 Implementation Scope | Extensible Interface / Future Hook |
| :--- | :---: | :--- | :--- | :--- |
| **1. Orbital Mobility** | R1 | `GeocentricConstantPositionMobilityModel` | Automated Skyfield/SGP4 startup pipeline $\rightarrow$ C++ $O(1)$ ECEF linear interpolation; reuses `GeographicPositions` for ground nodes and curved-Earth elevation ($\ge 10^\circ$). | `OrbitProvider` (swappable for live IPC / UAV trajectories). |
| **2. Dual-Mode Physical Channel** | R2 | `PropagationLossModel`, `PropagationDelayModel` | Ka-band ($20/30\text{ GHz}$) 3GPP TR 38.811/38.821 losses (FSPL, gases, shadowing, scintillation), geometric delay, and real-time Doppler. Switches cleanly between **nominal** (clear-sky) and **non-nominal** (weather/percentage degradation). | Weather profile provider (Copernicus datasets or simplified degradation curves). |
| **3. Dynamic ISL Manager** | R3 | `Channel`, `NetDevice` | Intra-plane & inter-plane LoS, range, and Earth-occlusion checks; dynamic Euclidean delay and ISL Doppler; emits `OnLinkUp`/`OnLinkDown` callbacks. | `IslPhyInterface` (V1 pluggable stub with configurable capacity, availability, and binary/gradual fault injection; future RF/optical PHY). |
| **4. Multi-Hop Mesh Routing** | R4 | `Ipv4RoutingProtocol` | Event-driven topology graph updated on ISL callbacks (no static snapshots, no AODV flooding); shortest-path/delay forwarding; IPv4 TTL decrement; telemetry logger (E2E latency, hop count, PDR, TTL drops, route churn). | `FaiserOrchestrationHook` (read-only telemetry export + future AI route/slice override). |
| **5. Multi-Beam Antennas** | R5 | `AntennaModel` | 3GPP TR 38.811 circular-aperture **Bessel** pattern on a hexagonal UV grid; user-configurable beam count (default 2–4 in V1) and per-beam frequencies (FRF=1 vs. FRF=3); directional VSAT ground terminal. | Full 19-beam wrap-around, active frequency hopping, and dynamic phased-array steering. |

---

## 4. Key Runtime Data Flows

1. **Startup (Before `Simulator::Run()`):** `NtnMobilityHelper` invokes the Skyfield script with the TLE file, epoch, duration, and step $\Delta t$ (e.g., $1\text{ s}$), loading the ECEF table into `OrbitProvider`.
2. **Packet Transmission (Service/Feeder Link):** `NtnPropagationLossModel` queries `NtnSgp4MobilityModel` for ECEF positions/velocities and `NtnBesselAntennaModel` for off-axis gain, applying either **nominal** or **non-nominal** Ka-band attenuation and Doppler.
3. **ISL Topology & Rerouting:** On each topology check or scheduled fault event, `IslManager` evaluates mutual LoS/occlusion and `IslPhyInterface` state (up, down, or degraded capacity). State transitions fire `OnLinkUp`/`OnLinkDown` callbacks into `NtnRoutingProtocol`, which recomputes affected IPv4 forwarding entries without control-plane flooding.
4. **Telemetry Collection:** Flow monitors and routing trace sources export per-run metrics (coupling loss, SINR, E2E latency, hop count, PDR, TTL drops, ISL duration, route-change frequency) to CSV for statistical post-processing.