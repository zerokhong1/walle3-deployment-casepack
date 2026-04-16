# walle3-deployment-casepack

Deployment-readiness and business-analysis package for **WallE3-VLM**.

This repository reframes [`walle3-vlm`](https://github.com/zerokhong1/walle3-vlm) from a pure robotics demo into a **pilot-ready deployment casepack** for roles such as Robotics Business Analyst Engineer, Deployment Analyst, Solution Analyst, or Product/Operations Analyst in robotics.

## Why this exists

The `walle3-vlm` repo already shows strong technical foundations:
- ROS 2 Jazzy + Gazebo Harmonic simulation
- Local Qwen2.5-VL-3B planning (INT4, ~2 GB VRAM)
- Dual-loop architecture: 50 Hz fast safety loop + background VLM inference (~5–8 s)
- LiDAR safety, camera low-obstacle detection, and anti-stuck recovery
- Six-state machine: IDLE → PLANNING → SEARCHING → APPROACHING → CONFIRMING → COMPLETED
- Bilingual natural-language commands (English & Vietnamese)

What this casepack adds is the **deployment layer**:
- Use-case prioritization (weighted scoring)
- BRD / functional & non-functional requirements
- BPMN-style process flows and UML-style diagrams
- User stories / backlog
- Traceability matrix (BO → requirements → KPI → evidence)
- Risk & compliance checklist
- Pilot rollout gates
- ROI workbook with 3 scenarios

## Selected Phase-1 deployment hypothesis

**Bounded warehouse / staging-zone support robot**
The robot receives a natural-language command such as "go to the orange box", identifies the target from the current camera scene, and navigates safely inside a bounded indoor cell to support low-complexity box/tote seeking tasks.

## Repository structure

```
walle3-deployment-casepack/
├── README.md
├── docs/
│   ├── 01_Executive_Summary_vi.md          ← executive framing and scope
│   ├── 02_Use_Case_Prioritization_vi.md    ← weighted use-case scoring and rationale
│   ├── 03_BRD_Requirements_vi.md           ← business objectives, FR/NFR, acceptance criteria
│   ├── 04_Process_Flows_BPMN_UML_vi.md    ← as-is/to-be, sequence flow, state flow
│   ├── 05_User_Stories_Backlog_vi.md       ← delivery backlog
│   ├── 06_Requirements_Traceability_vi.md  ← BO → requirements → KPI → evidence
│   ├── 07_Risk_Compliance_vi.md            ← risk register and compliance notes
│   ├── 08_Pilot_Rollout_and_Gates_vi.md    ← phased pilot plan and gating criteria
│   └── 09_Sources_and_Notes.md             ← source links and assumptions
├── data/
│   ├── use_case_scoring.csv                ← weighted use-case table
│   ├── requirements_traceability.csv       ← traceability matrix
│   ├── risk_register.csv                   ← risk register
│   └── backlog.csv                         ← user story backlog
└── model/
    └── WALLE3_Deployment_ROI_Model.xlsx    ← 3-scenario ROI workbook (editable)
```

## How to use this in an application

1. Put this repo next to `walle3-vlm`.
2. In your CV or interview, describe `walle3-vlm` as the **technical prototype** and this repo as the **deployment casepack**.
3. Show only 3 artifacts first:
   - Executive summary
   - Process flow + selected KPI
   - ROI workbook summary
4. Be explicit that business assumptions are synthetic and used for scenario planning.

## Strong interview line

> I did not stop at building a VLM robot prototype. I also translated it into a deployment-ready casepack with scoped use cases, requirements, KPI definitions, risk controls, and a 3-scenario ROI model.

## Source links

See [docs/09_Sources_and_Notes.md](docs/09_Sources_and_Notes.md).
