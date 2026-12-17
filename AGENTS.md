# AGENTS.md — Thesis Context: NTN Simulation Module for ns-3 (FAISER)

> Read this first. It is the persistent context for any agent working in this repo alongside Carlos (MEI, Universidade de Coimbra). If something here conflicts with a direct instruction from Carlos, follow Carlos and flag the conflict.

---

## 1. Who and what

- **Author:** Carlos, MEI (Master in Informatics Engineering), 2nd year, DEI/FCTUC, Universidade de Coimbra.
- **Group:** NCS group, Departamento de Engenharia Informática (advisors: David, Noé).
- **Project:** FAISER — *Framework for AI-driven SAGIN Enhancement and Resilience*. Collaboration between Macao Polytechnic University, University of Coimbra and University of Campinas.
- **Thesis goal:** design, develop and validate a specialised **Non-Terrestrial Network (NTN) simulation module for ns-3** (`contrib/`), focused on LEO mega-constellations, in the context of 6G Space-Air-Ground Integrated Networks (SAGIN).
- **Why it matters:** the module serves as the physically accurate, scalable network simulation underlay for validating *Edge-in-the-Sky* computing and AI-driven resource orchestration in FAISER. (Higher-layer AI orchestration and full 5G-NR upper-layer RRC/HARQ signaling are strictly **out of scope**.)
- **Language:** the thesis document is written in **English**. Supervisor meeting notes and informal discussions are often in **Portuguese**. Reply in the language Carlos writes in.

---

## 2. Guiding principle (from the supervisors)

**Build on existing, working tools and focus original effort where current simulators fail.** Do not rewrite `ns-3` core or build a meteorological/astrodynamics engine from scratch. At the same time, frame the work clearly as engineering **new, 3GPP-aligned capabilities** that do not exist in any current open-source tool (not merely "gluing" incompatible plugins together).

Implications for the agent:
- Before proposing to implement anything, first check whether an existing tool/library/module already does it, and say so.
- Scope must be bounded. Propose narrowing, not expanding.
- Design must be **strictly modular** (self-contained `ns-3` `contrib/` module, zero core `ns-3` edits) with decoupled, extensible interfaces so secondary features can be plugged in later while staying consistent with 3GPP baselines.

---

## 3. Architecture & Scope (5-Component `contrib/` Design)

The module extends native `ns-3` C++ base classes across five components mapped to Requirements **R1–R5**:

1. **Dynamic Astrodynamics (`MobilityModel` — R1):** Automated startup pipeline ingesting CelesTrak TLEs via **Skyfield/SGP4** into an `OrbitProvider` table in **ECEF** coordinates, with $O(1)$ C++ kinematic interpolation during simulation. Enforces curved-Earth visibility and configurable minimum elevation ($\ge 10^\circ$).
2. **Dual-Mode Physical Channel (`PropagationLossModel` / `PropagationDelayModel` — R2):** Ka-band (20/30 GHz) channel aligned with 3GPP TR 38.811 / TR 38.821, computing geometric delay and real-time Doppler. Switches cleanly between **nominal** (clear-sky reference baseline) and **non-nominal** (degraded weather/attenuation profiles).
3. **Configurable Multi-Beam Antennas (`AntennaModel` — R3):** 3GPP circular-aperture **Bessel** beam pattern on a hexagonal UV grid with user-configurable beam counts and frequencies (e.g., 2–4 beams in V1; active frequency hopping out of scope), paired with directional VSAT ground terminals.
4. **Dynamic ISL Manager (`NetDevice` / `Channel` — R4):** Dynamic intra-plane and inter-plane link setup/teardown based on distance, LoS, and Earth occlusion, with dynamic Euclidean delay and ISL Doppler. Isolates RF vs. optical ISL PHY details behind an abstract `IslPhyInterface` (extensible V1 stub supporting fault injection).
5. **Multi-Hop Mesh Routing & Telemetry (`Ipv4RoutingProtocol` — R5):** Event-driven topology-aware routing reacting to ISL `OnLinkUp`/`OnLinkDown` callbacks (avoiding Hypatia's static snapshots and `ns-3-leo`'s AODV flooding). Supports **transparent (bent-pipe)** mode for 3GPP calibration and **regenerative** mode (on-board IP forwarding + TTL decrement) for multi-hop ISL, plus an extensible hook for future FAISER AI orchestration.

---

## 4. Key Decisions & Supervisor Guidance

- **Nominal vs. Non-Nominal Terminology:** Adopt SATERA's *nominal* (ideal clear-sky) vs. *non-nominal* (degraded) terminology. Transparently use simplified degradation models (e.g., percentage signal/capacity reductions or increased failure/latency probability) rather than building a full meteorological engine from scratch.
- **Relevant Use-Case Scenarios (4 Scenarios):** Frame validation around *relevant use-case scenarios* (not "standardized scenarios") with repeated simulation runs for statistical rigor:
  1. **Earth Observation (1 Sat $\rightarrow$ 1 Ground Station):** 3GPP single-hop calibration (nominal vs. non-nominal Ka-band channel).
  2. **Multi-Beam Interference:** Configurable beam counts and frequency reuse (e.g., FRF=1 vs. FRF=3).
  3. **Maritime Multi-Hop (Ship $\rightarrow$ LEO $\rightarrow$ ISL Mesh $\rightarrow$ Gateway):** Regenerative multi-hop forwarding, including **Time-To-Live (TTL)** packet-drop metrics.
  4. **Fault Injection & Resilience:** Combines binary node/link outages with gradual channel degradation (e.g., 25% capacity drop).
- **Packaging & Reproducibility:** Containerized distribution (Docker) is a formal Non-Functional Requirement (NFR).
- **Formal Terminology:** Use *"extensible interfaces"* or *"pluggable stubs"* in the thesis manuscript instead of *"dummy"* modules.

---

## 5. Work Plan & Current Status (Dec 2026)

### Current Status
- **Chapter 1 (Introduction):** Drafted (Context & Motivation, Objectives, Document Structure).
- **Chapter 2 (Background & State-of-the-Art):** In progress (3GPP standards, LEO/ISL, channel/antenna modeling, and simulator review).
- **Chapter 3 (Problem Statement & Requirements):** Functional requirements (**R1–R5**), Non-Functional requirements (**NFR1–NFR4**), and Risk Analysis (**RK1–RK8**) drafted.
- **Chapter 4 (Proposed Solution):** High-level 5-component `contrib/` architecture and 4 validation scenarios defined; ready to formalize in LaTeX and begin prototyping.

### Agreed Thesis Outline
1. Introduction (Context and Motivation, Objectives, Document Structure)
2. Background & State of the Art (3GPP Standards; LEO Mega-Constellations & ISL; Environmental Channel & Antenna Modeling; Review of NTN Simulation Frameworks)
3. Problem Statement and Requirements (Technical Challenges, Functional & Non-Functional Requirements, Risk Analysis)
4. Proposed Solution (Modular Architecture, Component Design, Interfaces, Validation Scenarios)
5. Implementation (Prototype and Preliminary Results)
6. Results, Validation and Discussion
7. Conclusion and Future Work

---

## 6. Technical Reference: 3GPP TR 38.821 V16.2.0 (Key Facts)

Cite section/table numbers when using these values. Verify against the PDF before relying on any number in the thesis.

### 6.1 Reference Scenarios (Table 4.2-1)
| | Transparent | Regenerative |
|---|---|---|
| GEO | A | B |
| LEO, steerable beams (Earth-fixed) | C1 | D1 |
| LEO, beams move with satellite | C2 | D2 |

- **ISL requires a regenerative payload** (scenarios D). ISL may be RF or optical and is **out of the 3GPP study item scope**.
- Min elevation: $10^\circ$ (service and feeder). Study results apply to circular orbits $\ge 600\text{ km}$.

### 6.2 LEO Parameters (Table 4.2-2 and 7.1-1)
| Parameter | LEO 600 km | LEO 1200 km |
|---|---|---|
| Max distance sat–UE at $10^\circ$ elevation | 1,932 km | 3,131 km |
| Max RTD, transparent (service+feeder) | 25.77 ms | 41.77 ms |
| Max RTD, regenerative (service only) | 12.89 ms | 20.89 ms |
| Max differential delay within a cell | 3.12 ms | 3.18 ms |
| Max Doppler (Earth-fixed UE) | 24 ppm | 21 ppm |
| Max Doppler rate | 0.27 ppm/s | 0.13 ppm/s (Table 4.2-2) |

- Max beam footprint (LEO): 1000 km. Satellite relative speed: 7.56 km/s. Speed of light: 299,792,458 m/s.
- **Note:** Table 6.1.1.1-8 lists 0.09 ppm/s for 1200 km vs. 0.13 ppm/s in Table 4.2-2 (2021 CR correction). Flag and verify before citing.
- Spectrum: S-band ~2 GHz (service); **Ka-band: DL ~20 GHz, UL ~30 GHz**.
- **ISL (Sec. 8.4.1.2):** typical LEO one-way ISL propagation delay ~10 ms; availability ~99.999%.

### 6.3 System-Level Calibration & Link Budget (Sec. 6.1.1 & 6.1.3)
- Satellite antenna pattern: **Bessel function** (TR 38.811 Sec. 6.4.1), circular polarization.
- LEO-600 Set-1, Ka: 0.5 m aperture, EIRP density 4 dBW/MHz, Tx gain 38.5 dBi, 3 dB beamwidth $1.7647^\circ$, nadir beam diameter 20 km; UL G/T 13 dB/K.
- UE types: VSAT (Ka, 60 cm, 39.7 dBi Rx / 43.2 dBi Tx, 1.2 dB NF), handheld (S-band, omni, 7 dB NF).
- **Beam layout (Table 6.1.1.1-4):** hexagonal on UV plane, `ABS = sqrt(3) * sin(HPBW/2)`. Frequency reuse options: 1, 2 (polarization), 3.
- **Priority-1 calibration cases (Table 6.1.1.1-9):** 1, 2, 6, 7, 9, 10, 14, 15.
- **Link budget (Sec. 6.1.3):** `CNR = EIRP + G/T - k - FSPL - L_atm - L_shadow - L_scint - L_pol - L_add - 10*log10(B)` ($k = -228.6\text{ dBW/K/Hz}$). Reference values in Table 6.1.3.3-1 (SC1…SC30).

### 6.4 Ephemeris (Annex A, Sec. 7.3.6)
- TLE $\rightarrow$ **SGP4** $\rightarrow$ TEME $\rightarrow$ ECEF. TLE accuracy degrades with time; cache validated snapshots for reproducible runs.

---

## 7. Related Work Precedent (YAFS_NTN — Luís Neto, UC 2025)

Prior dissertation in the same NCS group (Python/YAFS, Cloud-to-Thing focus):
- **Precedent reused:** Precomputing Skyfield satellite positions outside the DES hot path; 4-link ISL grid (2 intra-plane, 2 inter-plane) with LoS feasibility test $\|uv\| \le \sqrt{h_p(h_p+2R_E) + h_q(h_q+2R_E)}$.
- **Limitations we go beyond:** Ideal links (no weather/degradation), fixed circular coverage, no antenna patterns, no packet-level IP/3GPP stack.

---

## 8. Engineering Environment & Known Issue (`ns-3` + Sionna-RT)

- Local `ns-3` path: `~/Documents/Faculdade/MEI/2ºAno/Tese/Apps/` (kept outside this Git repo).
- Environment: Ubuntu, Python 3.12 venv `ns3venv` (`sionna==1.2.0`, `sionna-rt==1.2.0`, `pybind11==2.11.1`, `cppyy==3.5.0`).
- **Known structural issue:** `SionnaRtChannelModel` uses `pybind11::embed` and owns its own Python interpreter, which causes a **SIGSEGV** when combined with `ns-3` Python bindings (`cppyy`).
- **Implication:** Compiled C++ path works cleanly (`./ns3 run sionna-rt-channel-example`). Prefer C++ modules/scripts for `ns-3` simulation code; keep Python (`skyfield`) decoupled as an external startup pipeline.

---

## 9. How the Agent Should Work with Carlos

### Working Agreements
- **Surgical, minimal edits.** Preserve Carlos's wording and structure; do not rewrite whole files unless asked.
- **Ask before structural changes** (moving/renaming files, restructuring chapters, changing architecture, adding dependencies).
- **Step-by-step rigor** for quantitative calculations (link budgets, delays, Doppler, geometry) with units.
- **No invented citations, parameters, or results.** Flag missing sources; cite 3GPP sections/tables for standard values.
- **Keep `docs/` and `thesis/` in sync:** `docs/*.md` are concise engineering specs (tables & bullet points); `thesis/*.tex` is formal academic prose. Whenever a requirement, scenario, or architectural decision changes, update the relevant `docs/*.md` file and flag which `.tex` file needs to match.

### LaTeX & Writing Conventions (`thesis/`)
- **Language & tone:** Formal, concise academic English.
- **Bibliography:** `\bibliographystyle{plainnat}` — use `\citep{...}` and `\citet{...}` (avoid bare `\cite{...}`).
- **Acronyms:** Use automatic acronym management (`\gls{...}`). Write acronyms out in full (without `\gls`) in the Abstract and Conclusion.
- **Terminology:** Use *nominal* / *non-nominal* (SATERA), *relevant use-case scenarios*, and *extensible interfaces* (not "dummy").

### Code Conventions (Upcoming Implementation)
- Self-contained `contrib/` module; no edits to `ns-3` core.
- Precompute deterministic orbital propagation outside the DES hot path.
- Add unit tests verifying against 3GPP TR 38.821 reference tables (link budgets, delays, Doppler).

---

## 10. Open Questions (Pending Final Sign-Off)

1. **V1 Multi-Beam Cap:** Finalize default beam count per satellite for V1 (e.g., 2–4 beams) while keeping the count user-configurable.
2. **ISL PHY Stub Detail:** Define exact parameters exposed by the V1 `IslPhyInterface` stub (capacity, availability, fault-injection hooks).
3. **Channel Implementation Path:** Confirm analytic 3GPP TR 38.811 C++ implementation vs. Sionna-RT integration for Ka-band scenarios.
4. **Compute Server Access:** Arrange departmental server access for dense multi-plane constellation benchmarks.

---

## 11. Repository File Map

| Path | Purpose |
|---|---|
| `AGENTS.md` | Persistent context, technical reference, and working rules (this file) |
| `README.md` | Repository overview, structure, and LaTeX build commands |
| `docs/requirements.md` | Concise Functional (**R1–R5**) and Non-Functional (**NFR1–NFR4**) specs |
| `docs/scenarios.md` | The 4 validation scenarios (nominal, non-nominal, TTL, fault injection) |
| `docs/architecture.md` | 5-component `contrib/` design, payload modes, and C++ interface boundaries |
| `docs/risks.md` | Project risk register (**RK1–RK8**) and mitigation strategies |
| `thesis/` | LaTeX dissertation source (`main.tex`, `text/`, `figures/`, `references.bib`) |