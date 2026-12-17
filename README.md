# NTN Simulation Module for ns-3 (MSc Thesis)

Master's dissertation in Informatics Engineering (MEI) at DEI/FCTUC, University of Coimbra (NCS Group), developed within the **FAISER** (*Framework for AI-driven SAGIN Enhancement and Resilience*) project.

## Overview

This repository organizes the dissertation manuscript, engineering specifications, and (upcoming) `ns-3` module code for a modular, 3GPP-aligned **Non-Terrestrial Network (NTN)** simulation framework focused on LEO constellations.

Core focus areas:
- **Dynamic Astrodynamics:** Real orbital propagation (CelesTrak TLEs via Skyfield/SGP4) in ECEF coordinates, coupled with fast C++ interpolation.
- **3GPP Physical Channel:** Dual-mode (*nominal* clear-sky vs. *non-nominal* degraded) Ka-band channel aligned with 3GPP TR 38.811 / TR 38.821.
- **Multi-Beam Antennas:** Configurable directional circular-aperture (Bessel) antenna modeling and directional VSAT ground terminals.
- **Dynamic ISL & Multi-Hop Routing:** Topology-aware satellite-to-satellite link management and multi-hop forwarding with extensible interfaces for future ISL PHY models and FAISER AI orchestration.

## Repository Structure

```text
msc-thesis-ntn-ns3/
├── AGENTS.md              # Persistent context and working rules for AI assistants
├── README.md              # Project overview and build instructions
├── .gitignore             # Excludes LaTeX build artifacts and temporary files
├── docs/                  # Concise engineering specs (kept in sync with thesis/)
│   ├── requirements.md    # Functional (R1–R5) and Non-Functional (NFR1–NFR4) requirements
│   ├── scenarios.md       # Validation scenarios (nominal, non-nominal, fault injection)
│   ├── architecture.md    # Modular ns-3 contrib/ design and interface boundaries
│   └── risks.md           # Project risk register (RK1–RK8)
└── thesis/                # LaTeX dissertation source, figures, and bibliography
```

*(Implementation directories such as `ntn-leo/`, `scenarios/`, and `docker/` will be added as the practical phase progresses.)*

## Building the Dissertation

From inside the `thesis/` directory:

```bash
latexmk -pdf -interaction=nonstopmode main.tex
```

To clean auxiliary build files:

```bash
latexmk -c
```

## Development Environment (Reference)

- **OS:** Ubuntu Linux
- **Simulator:** `ns-3` (built with C++ examples/tests; kept outside this repository)
- **Orbital Propagation:** Python 3.12 (`skyfield`)
- **Bibliography:** Zotero + Better BibTeX exported to `thesis/references.bib` (`plainnat`)
- **Packaging (Planned):** Containerized Linux environment (Docker) for reproducible runs

## Author

- **Carlos** — MEI, Departamento de Engenharia Informática, Universidade de Coimbra