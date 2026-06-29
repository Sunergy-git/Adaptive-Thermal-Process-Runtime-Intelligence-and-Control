# Adaptive-Thermal-Process-Runtime-Intelligence-and-Control
Research-oriented reference architecture for physics-informed operational state estimation and advisory systems in industrial thermal process applications.

## Research Context
 
This repository documents a research-oriented architecture and its first validated instantiation.
### Overview

Industrial thermal process systems frequently operate under incomplete observability, where operationally significant internal process conditions cannot be measured directly using practical instrumentation.

ATPRIC documents a research-oriented reference architecture for physics-informed operational state estimation and supervisory advisory systems under these practical instrumentation constraints.

The framework is demonstrated through AGCS (Adaptive Gasification Control System), a reduced-order implementation targeting downdraft biomass gasification.

The central research problem is:
 
> **Can physics-constrained state estimation, formulated with explicit instrumentation constraints and confidence calibration as a primary validation target, reliably reconstruct operationally significant hidden states in fixed-bed thermochemical conversion systems under sparse instrumentation — and can those estimates provide a defensible foundation for model-based supervisory decision support?**
 
This question is addressed through AGCS — the Adaptive Gasification Control System — the first instantiation of the ATPRIC framework, targeting downdraft gasification systems as the initial validated case.
 
ATPRIC is not a deployed product. It is a research framework at demonstrator stage. The physics layer is implemented and documented. The state estimation layer is implemented but not yet validated against real process data. Validation against experimental or plant data constitutes the explicit next step, structured as the Master's thesis research direction described in [`docs/thesis-research-direction.md`](docs/thesis-research-direction.md).
 
---
 
### Framework Layers
 
```
ATPRIC Framework
│
├── Physics Engine (PE)
│   Reusable reduced-order physics primitives.
│   Process-agnostic. Thermal balance, pressure dynamics,
│   flow distribution, reaction approximation.
│   Implemented. References: Basu (2010), Higman & van der Burgt (2008).
│
├── Digital Twin (DT)
│   Plant-specific operational manifestation layer.
│   Instantiated per system class (AGCS for downdraft gasification).
│   Implemented for downdraft gasifier. Not yet validated against real data.
│
├── State Estimation Layer
│   Hidden-state reconstruction under partial observability.
│   Target states: tar accumulation probability, channeling probability,
│   char bed depletion tendency.
│   Implemented with confidence propagation. Not yet calibrated.
│
├── Operational Intelligence Layer
│   Causal reasoning on inferred state-space.
│   Fault classification, operator-assistive guidance, deviation detection.
│   Advisory output only. Operator authority unconditional.
│
└── IO Interface
    Read-only connectivity to existing plant instrumentation.
    OPC-UA, Modbus TCP/RTU, historian replay.
    Non-invasive. No write authority in current configuration.
```
 
---
 
### Current Development Status
 
| Layer | Status | Notes |
|---|---|---|
| Physics Engine | Implemented | Thermal balance, pressure, flow, reaction modules |
| Digital Twin (AGCS) | Implemented | Downdraft gasifier specific |
| State Estimation | Implemented, uncalibrated | Not validated against real process data |
| Operational Intelligence | Demonstrator | Causal logic, fault classification |
| MHE formulation | Documented, not implemented | Thesis research direction |
| IO Interface | Architecture defined | OPC-UA, Modbus adapters planned |
| Real data validation | Not yet conducted | Explicit thesis objective |
 
---
 
### ATPRIC → AGCS: Instantiation Model
 
ATPRIC defines the reusable framework architecture. AGCS is the first system-specific instantiation.
 
```
ATPRIC (Framework)
│
│   Provides:
│   ── Reusable physics primitives
│   ── State estimation methodology
│   ── Operational intelligence architecture
│   ── Deployment philosophy
│
└── AGCS (Instantiation: Downdraft Gasification)
        │
        │   Adds:
        │   ── Gasifier-specific digital twin
        │   ── Topology and calibration profiles
        │   ── Fault class definitions for gasification
        │   ── Process-specific hidden state definitions
        │
        └── [Future instantiations: furnaces, thermal oil, pyrolysis]
```
 
The separation is intentional: physics primitives in the ATPRIC layer are reusable across thermal system classes. Plant-specific logic, topology, and calibration remain in the instantiation layer. This means the estimation methodology developed and validated for AGCS is architecturally transferable to subsequent system classes without modifying the framework core.
 
---
 
### Thesis Research Direction
 
The proposed Master's thesis work investigates:
 
*"Whether moving horizon estimation, formulated with the physical constraints already encoded in this reduced-order model, can produce hidden-state estimates for channeling probability, tar accumulation tendency, and bed depletion whose stated confidence is empirically well-calibrated — not merely accurate on average, but reliable about its own uncertainty — across the operating envelope documented in the AGCS instrumentation constraints."*
 
Full research direction, methodology, and validation structure: [`docs/thesis-research-direction.md`](docs/thesis-research-direction.md)
 
---
 
### Repository Structure
 
```
ATPRIC/
├── README.md                              ← this file
├── docs/
│   ├── framework-architecture.md         ← full layer architecture
│   ├── thesis-research-direction.md      ← research question and methodology
│   ├── operational-intelligence.md       ← advisory layer philosophy
│   ├── deployment-philosophy.md          ← read-only, non-invasive approach
│   └── system-instantiation-model.md     ← how ATPRIC → AGCS works
│
├── atpric/                               ← framework-level implementation
│   ├── physics/
│   │   ├── thermal_balance.py            ← first-order lag, heat loss
│   │   ├── pressure_dynamics.py          ← Ergun-based reduced-order model
│   │   └── flow_distribution.py         ← tuyere asymmetry estimation
│   └── core/
│       ├── state_container.py            ← ProcessState with confidence
│       └── confidence_propagation.py     ← sensor → estimate confidence chain
│
├── instantiations/
│   └── agcs/
│       ├── README.md                     ← AGCS as ATPRIC instantiation
│       └── [links to AGCS-Demonstrator repo]
│
├── operational_intelligence/
│   ├── README.md
│   ├── state_estimation/
│   │   ├── hidden_state_inference.py
│   │   └── confidence_propagation.py
│   ├── advisory/
│   │   ├── fault_classifier.py
│   │   └── operator_guidance.py
│   └── mhe_interface/
│       └── mhe_structure.md              ← MHE formulation, documented not implemented
│
├── demo/
│   └── index.html                        ← operational demonstrator
│
└── config/
    └── system_parameters.yaml
```
 
---
 
### Intended Audience
 
This repository is directed at process engineers, control systems researchers, and thermal process researchers with working knowledge of gasification systems, reduced-order process modelling, or state estimation for industrial systems. Technical framing assumes familiarity with instrumentation constraints in industrial thermal processes and reduced-order modelling conventions.
 
---
 
### What This Repository Does Not Claim
 
- The state estimation layer has not been validated against real plant or experimental data.
- The MHE formulation is documented as a research direction, not implemented.
- The system does not claim real-time control authority at any layer in the current configuration.
- Confidence scores in the current demonstrator are structurally propagated but not empirically calibrated.
These are not omissions. They define the boundary between what has been built and what constitutes the open research question.
 
---
 
### Contact
 
Technical correspondence via GitHub Issues or profile contact.
