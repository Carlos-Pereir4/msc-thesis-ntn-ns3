# Project Risk Register (`ntn-leo` for `ns-3`)

> Concise engineering reference kept in sync with **Chapter 3 (Section 3.3 — Risk Analysis)** of `thesis/`.

---

## 1. Rating Scale & Inclusion Criteria

* **Likelihood (L):** `1` = Unlikely, `2` = Possible, `3` = Likely
* **Impact (I):** `1` = Low, `2` = Moderate, `3` = High
* **Exclusion Rule (Dec 14 Advising Decision):** *Overly broad scope / scope creep* is intentionally **excluded** from the thesis risk register, as scope control is a project-management responsibility rather than a technical/scientific risk.

---

## 2. Risk Matrix (RK1–RK8)

| ID | Risk | L | I | Consequence | Mitigation Strategy |
| :--- | :--- | :-: | :-: | :--- | :--- |
| **RK1** | **`ns-3` Version & Module Conflicts** | 3 | 2 | Build failures or API incompatibilities when combining extensions built for different `ns-3` versions (e.g., `pybind11`/`cppyy` conflicts). | Pin a single stable `ns-3` version early, isolate all custom code inside `contrib/ntn-leo/` (zero core edits), and package the toolchain in Docker. |
| **RK2** | **Simulation Runtime & Scalability Bottlenecks** | 2 | 2 | Dense LEO constellation runs exceed local RAM (16 GB) or take too long to execute. | Pre-propagate deterministic Skyfield/SGP4 orbits at startup with $O(1)$ C++ interpolation; use departmental servers for large multi-plane benchmarks. |
| **RK3** | **Insufficient Simulation Realism** | 2 | 2 | Simplified channel, weather, or ISL abstractions produce results that diverge from real-world or 3GPP behavior. *(Note: does not invalidate the architectural contribution, but weakens validation.)* | Calibrate the **nominal** clear-sky baseline against 3GPP TR 38.821 reference tables (coupling loss, delay, Doppler) and explicitly document all modeling assumptions. |
| **RK4** | **External Tool & Library Maturity** | 2 | 2 | Unmaintained, unstable, or breaking third-party tools/libraries (e.g., Skyfield, CelesTrak, Copernicus APIs, or external `ns-3` modules) disrupt ingestion or execution. | Audit tool maturity before adoption, decouple external tools behind clean C++ interfaces, pin library versions in Docker, and cache validated TLE/weather snapshots locally. |
| **RK5** | **C++ & `ns-3` Learning Curve** | 2 | 2 | Slower implementation velocity and extended debugging cycles when extending native `ns-3` base classes. | Start with small, isolated `ns-3` prototypes and finalize component interfaces (`docs/architecture.md`) before full implementation. |
| **RK8** | **Hardware Failure or Data Loss** | 1 | 2 | Loss of local code, simulation scripts, or LaTeX manuscript drafts. | Commit all code, specs, and LaTeX files continuously to the remote private Git repository (and Overleaf/Zotero backups). |

---

## 3. Sync Note for `thesis/`
* When updating **Section 3.3 (Risk Analysis)** in `thesis/`, ensure *Scope Creep* is removed from the LaTeX table and that **RK3 (Insufficient Simulation Realism)** and **RK4 (External Tool & Library Maturity)** are reflected to match the December 14 meeting decisions.
