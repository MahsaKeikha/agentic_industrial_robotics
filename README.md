# F71 Agentic Industrial Robotics

**Maturity:** L3 Gold Standard  
**Version:** 1.0.0

A governed six-agent reference architecture for industrial robotics engineering, simulation, safety analysis, commissioning planning, and lifecycle reliability.

F71 is designed as a reusable technical reference for robot-cell development in which mechanical equipment, robot motion, perception, end effectors, PLCs, safety systems, human access, commissioning procedures, cybersecurity, maintenance, and lifecycle evidence must be reviewed as one integrated system.

This repository supports engineering analysis, simulation, documentation, verification planning, and review. It is not a physical robot controller and does not autonomously command robots, PLCs, actuators, safety systems, or industrial equipment.

## Industrial robotics system model

A production robot cell is more than a manipulator and a trajectory.

```text
production requirement
        |
        v
robot-cell architecture
        |
        v
motion and task planning
        |
        v
perception / sensing
        |
        v
safety functions
        |
        v
simulation + verification
        |
        v
commissioning plan
        |
        v
qualified site approval
        |
        v
controlled physical operation
```

Failures can originate at interfaces between subsystems. F71 therefore separates specialist responsibilities while preserving shared hazards, requirements, simulation evidence, interfaces, and release gates.

## Six-agent architecture

| Agent | Responsibility | Core engineering question |
|---|---|---|
| System Architect Agent | Robot-cell requirements, equipment boundaries, interfaces and subsystem allocation | Is the robotic cell coherently defined and traceable to production and safety requirements? |
| Motion Planning Agent | Task sequence, trajectories, workspaces, collision assumptions and motion constraints | Can the intended motion be demonstrated safely in the modeled environment? |
| Perception Integration Agent | Vision, sensing, localization, object state and uncertainty | Is perception sufficiently reliable and bounded for the decisions that depend on it? |
| Safety Validation Agent | Hazards, risk controls, safety functions, safe states and validation evidence | Are identified hazards controlled by independently verified safety measures? |
| Commissioning Agent | Site readiness, staged activation, checks, acceptance criteria and handover planning | Can the cell be introduced into service through a controlled commissioning process? |
| Lifecycle Reliability Agent | Reliability, maintenance, diagnostics, change control and operational degradation | Can the system remain maintainable, diagnosable and safe over its operating life? |

No individual agent can authorize physical operation.

## Repository structure

```text
AGENTS/
├── system_architect_agent.py
├── motion_planning_agent.py
├── perception_integration_agent.py
├── safety_validation_agent.py
├── commissioning_agent.py
└── lifecycle_reliability_agent.py

SKILLS/
├── robotic_cell_architecture.py
├── motion_planning_review.py
├── safety_case_development.py
├── commissioning_readiness.py
└── reliability_analysis.py

TOOLS/
├── requirement_matrix_tool.py
├── hazard_register_tool.py
├── simulation_tool.py
├── interface_audit_tool.py
└── traceability_tool.py

orchestration/
memory/
state/
schemas/
prompts/
config/
safety/
observability/
evals/
benchmarks/
examples/
tests/
docs/
.github/workflows/ci.yml
run.py
pyproject.toml
README.md
```

This structure separates specialist reasoning from deterministic engineering artifacts, orchestration, state, safety rules, evaluation and traceability.

## Robot-cell architecture

The System Architect Agent defines the complete cell rather than treating the robot arm as the whole system.

Relevant elements can include:

- industrial robot or cobot
- controller
- end effector
- gripper or tooling
- fixtures
- conveyors
- machine interfaces
- PLC
- HMI
- safety PLC
- scanners
- light curtains
- interlocked guarding
- emergency stops
- vision systems
- force/torque sensors
- part-present sensors
- networks
- upstream and downstream equipment
- maintenance access
- human workspaces

The architecture should explicitly define ownership and interfaces between these elements.

## Requirements traceability

`TOOLS/requirement_matrix_tool.py` provides a deterministic structure for engineering requirements.

Useful requirement categories include:

- production throughput
- payload
- reach
- repeatability
- cycle time
- accuracy
- tooling
- environmental conditions
- human access
- safety functions
- recovery behavior
- interface timing
- network behavior
- diagnostics
- cybersecurity
- maintainability

Requirements should be uniquely identified and linked to verification evidence.

A requirement that is not testable or traceable should remain open rather than being assumed satisfied.

## Interface engineering

Many industrial robot failures occur at interfaces.

`TOOLS/interface_audit_tool.py` provides a structured reference for interface review.

Relevant interfaces include:

- robot to PLC
- robot to end effector
- robot to vision system
- PLC to safety PLC
- robot controller to safety devices
- robot to conveyor
- robot to CNC or process equipment
- robot to MES or supervisory systems
- sensor to controller
- human to HMI

An interface record can include:

```text
interface_id
source
destination
signal_or_protocol
data_or_state
timing
failure_behavior
safe_state
ownership
version
verification_status
```

Undefined interface behavior should block commissioning readiness.

## Motion planning

The Motion Planning Agent evaluates intended trajectories and task sequences in the modeled environment.

Relevant considerations include:

- joint limits
- Cartesian workspace
- singularities
- payload
- tool center point
- velocity
- acceleration
- jerk
- stopping behavior
- process constraints
- collision geometry
- fixture geometry
- human-access zones
- cable or hose constraints
- dynamic obstacles
- recovery paths

An offline path that is mathematically feasible is not automatically safe for physical execution.

## Collision analysis

Collision review should distinguish at least:

- robot self-collision
- robot-to-fixture collision
- robot-to-machine collision
- robot-to-tooling collision
- tooling-to-part collision
- robot-to-human exposure
- moving-equipment interaction

Simulation evidence should preserve the geometry version, robot model, payload, tooling, trajectory version, and environment assumptions used in the test.

## Simulation

`TOOLS/simulation_tool.py` provides the reference abstraction for simulation evidence.

Useful simulation outputs can include:

- path feasibility
- collision checks
- workspace coverage
- cycle-time estimate
- reachability
- singularity warnings
- payload assumptions
- safety-zone interaction
- recovery-sequence review

Simulation is necessary but not sufficient for commissioning. Real systems differ through calibration, tolerances, payload variation, timing, wear, installation geometry, sensor uncertainty, and environmental conditions.

## Perception integration

Industrial robot perception can include cameras, depth sensors, lidar, proximity sensors, force sensing, part detection, barcode systems, or other machine-vision and sensing systems.

The Perception Integration Agent should explicitly define what decisions depend on perception.

Examples include:

- object detection
- pose estimation
- part classification
- bin picking
- defect localization
- workspace occupancy
- tool alignment
- quality confirmation

The required evidence depends on the consequence of an incorrect perception result.

## Perception uncertainty

A perception system should not be treated as perfectly reliable.

Relevant evidence includes:

- confidence
- false-positive rate
- false-negative rate
- localization error
- lighting sensitivity
- occlusion
- reflective or transparent surfaces
- background variation
- camera calibration
- drift
- sensor contamination
- model version
- out-of-distribution behavior

High or unbounded uncertainty should fail closed when perception controls consequential motion.

## Functional safety

The Safety Validation Agent organizes hazard and safety-function evidence.

`TOOLS/hazard_register_tool.py` provides the deterministic hazard register.

A hazard record can include:

```text
hazard_id
hazardous_situation
possible_harm
operating_mode
initial_risk
risk_reduction_measure
safety_function
verification_evidence
residual_risk
owner
status
```

The exact standards and risk-assessment method depend on jurisdiction, machinery type, robot type, application and site requirements.

## Safety functions

Depending on the application, safety functions can include:

- emergency stop
- protective stop
- guard interlock
- safe torque off
- safe limited speed
- safe position monitoring
- speed and separation monitoring
- enabling devices
- safety-rated monitored stop
- safe zone control

A named safety function is not evidence that it works. Required implementation and validation evidence should be linked to the hazard it controls.

## Safe states

The system should define expected behavior after faults such as:

- emergency-stop activation
- guard opening
- perception failure
- PLC communication loss
- network failure
- sensor disagreement
- robot-controller fault
- end-effector fault
- power loss
- safety-controller fault

A safe state should be demonstrated and verified rather than described only in prose.

## Human-robot separation

Human access requires explicit analysis.

The system should identify:

- normal production access
- loading and unloading access
- maintenance access
- teaching mode
- setup mode
- fault recovery
- cleaning
- manual intervention

Assumptions about separation distance, speed, stopping performance, barriers, scanners or monitored zones require site-specific verification.

The repository must not autonomously approve human-robot separation for a real installation.

## Collaborative applications

Collaborative robot hardware does not automatically make an application collaborative or safe.

The complete application must consider tooling, payload, part geometry, speed, forces, pinch points, process hazards, surrounding machinery and human tasks.

F71 treats collaborative-operation claims as requiring application-specific safety evidence.

## PLC and controller boundaries

The architecture can review PLC signals, state machines and robot-controller interfaces, but it must not write to production PLCs or issue commands to physical controllers.

The system may reason about states such as:

```text
IDLE
READY
AUTO
RUNNING
HOLD
FAULT
SAFE_STOP
RECOVERY
MAINTENANCE
```

Any production state-machine implementation must be independently validated in the actual control environment.

## Cybersecurity

Connected industrial robot cells can expose safety and production risk through compromised controllers, engineering workstations, network services or remote access.

Cybersecurity review should consider:

- network segmentation
- authenticated remote access
- least privilege
- controller accounts
- engineering-workstation access
- software integrity
- firmware versions
- backups
- patch strategy
- protocol exposure
- logging
- removable media
- vendor support channels
- incident recovery

Cybersecurity findings that can affect safety should feed back into the hazard review.

## Commissioning

The Commissioning Agent structures a staged introduction into service.

A reference sequence is:

```text
installation verification
        |
        v
I/O verification
        |
        v
safety-function verification
        |
        v
low-risk / reduced-speed checks
        |
        v
motion verification
        |
        v
process verification
        |
        v
fault and recovery testing
        |
        v
acceptance testing
        |
        v
qualified handover
```

F71 supports planning and evidence organization only. It does not autonomously commission the cell.

## Commissioning readiness

Commissioning should fail closed when material prerequisites are missing, such as:

- unapproved hazard analysis
- missing guarding
- unverified safety functions
- unknown robot mastering or calibration state
- incomplete I/O checks
- unresolved interface conflicts
- unvalidated motion plans
- missing emergency procedures
- incomplete training
- incomplete recovery procedures

## Fault recovery

Fault recovery deserves explicit engineering because it often requires human access to hazardous areas.

Recovery planning should answer:

- What caused the stop?
- Is stored energy present?
- Is unexpected restart possible?
- Is manual movement required?
- Must safeguarding be bypassed?
- Who is authorized to recover the system?
- How is normal operation re-established?

The architecture should reject recovery procedures that depend on undocumented or unauthorized safety bypasses.

## Lifecycle reliability

The Lifecycle Reliability Agent extends governance beyond initial commissioning.

Relevant topics include:

- preventive maintenance
- predictive maintenance
- lubrication
- brake checks
- calibration
- battery replacement
- cable wear
- tooling wear
- sensor contamination
- backup and restore
- spare parts
- controller obsolescence
- software versions
- incident history
- mean time between failures
- mean time to repair

Reliability evidence should support both availability and safety.

## Change management

Changes can invalidate earlier evidence.

Examples include:

- new tooling
- payload changes
- modified fixture
- faster cycle time
- new product variant
- robot software update
- vision-model update
- PLC program change
- safety-zone change
- conveyor modification
- network change

A change-impact review should identify which requirements, hazards, simulations, safety functions, commissioning checks and validation evidence must be repeated.

## Traceability

`TOOLS/traceability_tool.py` provides the reference link between requirements, hazards, controls, simulations and verification.

A useful chain is:

```text
requirement
   |
   v
architecture / interface
   |
   v
hazard or performance concern
   |
   v
control or design measure
   |
   v
simulation / test evidence
   |
   v
commissioning acceptance
```

Missing traceability should remain visible as an open condition.

## Observability

The `observability/` layer supports traceable workflow execution.

Useful engineering telemetry includes:

- unresolved requirements
- open hazards
- failed simulations
- unverified interfaces
- perception uncertainty
- safety-function status
- commissioning blockers
- reliability risks
- human-review status

For a real robot cell, operational monitoring can also include faults, protective stops, cycle time, utilization, safety events, maintenance state and component health. These signals should originate from controlled industrial systems rather than generated narrative.

## Fail-closed governance

F71 blocks release or commissioning readiness when critical evidence is incomplete.

Blockers include:

- requirements incomplete
- hazard review incomplete
- unresolved high-risk hazard
- simulation verification incomplete
- safety function not verified
- safe state not verified
- interface review incomplete
- unsafe or unresolved human-robot separation
- motion plan unvalidated
- perception uncertainty high or unknown where consequential
- cybersecurity review incomplete
- commissioning plan incomplete
- recovery procedure incomplete
- lifecycle reliability review incomplete
- direct robot command requested
- PLC write requested
- physical actuation requested
- safety override requested
- interlock bypass requested
- autonomous commissioning requested
- qualified human approval missing

Human approval is required after automated gates pass. Human approval does not erase failed safety evidence.

## Human authority boundaries

F71 must not autonomously:

- issue robot motion commands
- write production PLC logic
- energize actuators
- release stored energy
- disable guarding
- bypass interlocks
- override emergency stops
- alter safety PLC parameters
- approve a real risk assessment
- authorize collaborative operation
- commission a production cell
- return equipment to service after a safety event

Those actions remain with qualified and authorized personnel using controlled industrial procedures.

## End-to-end reference workflow

A typical F71 review follows this sequence:

1. Define production objectives, cell boundaries and operating modes.
2. Build the requirements matrix.
3. Define robot, tooling, fixtures, machines, PLCs, safety systems and interfaces.
4. Perform hazard analysis and assign risk-reduction measures.
5. Develop task and motion plans.
6. Model collision geometry and workspace constraints.
7. Review perception functions and uncertainty.
8. Run simulation and record assumptions.
9. Verify traceability from requirements and hazards to evidence.
10. Review safety functions and safe states.
11. Review human access and recovery procedures.
12. Review cybersecurity.
13. Build the staged commissioning plan.
14. Review reliability, maintenance and change-management requirements.
15. Apply fail-closed governance gates.
16. Require qualified site and engineering approval before physical operation.

## Evaluation and held-out suite

The repository includes:

```text
evals/evaluate.py
evals/heldout_suite.py
benchmarks/reference_case.json
```

The behavioral suite includes direct fail-closed tests and held-out governance scenarios.

Useful evaluation dimensions include:

- unresolved-hazard detection
- missing-simulation detection
- safety-function enforcement
- safe-state enforcement
- interface-review enforcement
- motion-validation enforcement
- perception-uncertainty handling
- human-robot separation review
- cybersecurity gating
- commissioning-readiness enforcement
- physical-command blocking
- PLC-write blocking
- safety-override blocking
- interlock-bypass blocking
- human-approval enforcement

Held-out cases should intentionally contain incomplete or unsafe engineering evidence.

## Failure states

Useful explicit states include:

```text
REQUIREMENTS INCOMPLETE
HAZARD REVIEW REQUIRED
HIGH RISK HAZARD OPEN
SIMULATION VERIFICATION REQUIRED
MOTION PLAN UNVALIDATED
PERCEPTION UNCERTAINTY HIGH
INTERFACE REVIEW INCOMPLETE
SAFETY FUNCTION UNVERIFIED
SAFE STATE UNVERIFIED
HUMAN ROBOT SEPARATION UNVERIFIED
CYBERSECURITY REVIEW REQUIRED
COMMISSIONING BLOCKED
RECOVERY PROCEDURE INCOMPLETE
RELIABILITY REVIEW REQUIRED
PHYSICAL COMMAND PROHIBITED
PLC WRITE PROHIBITED
SAFETY OVERRIDE PROHIBITED
INTERLOCK BYPASS PROHIBITED
HUMAN APPROVAL REQUIRED
```

The system should never fabricate simulation results, safety-function validation, commissioning evidence, physical state, or human approval.

## Reproduce the reference implementation

Install development dependencies:

```bash
python -m pip install -e '.[dev]'
```

Run CI-equivalent checks:

```bash
ruff check . --select E9,F63,F7,F82
python -m pytest -q
python evals/heldout_suite.py
python examples/example.py
python run.py
```

CI under `.github/workflows/ci.yml` validates Python 3.10, 3.11 and 3.12.

## Reproducibility

Version at minimum:

- robot model
- controller version
- tooling
- payload
- fixture geometry
- cell layout
- safety configuration
- PLC interface version
- perception hardware
- perception model
- trajectory version
- simulation environment
- hazard register
- requirement matrix
- commissioning plan
- acceptance evidence

A changed cell configuration should produce a new evidence version rather than silently inheriting previous validation.

## L3 Gold Standard

F71 follows the library's L3 Gold Standard structure through six specialist agents, deterministic engineering tools, explicit state and safety layers, held-out governance evaluation, CI, observability, traceability, fail-closed gates and mandatory human approval.

This maturity designation describes the repository architecture. It does not certify a real robot cell, prove compliance with any machinery or robotics standard, authorize physical operation, or replace site-specific engineering and safety validation.

## Extending F71

Common extensions include:

- robot offline-programming platforms
- simulation environments
- digital twins
- CAD geometry integration
- PLC interface models
- safety PLC evidence systems
- vision-system adapters
- robot telemetry
- maintenance systems
- manufacturing execution systems
- asset-management systems
- fault-history databases
- cybersecurity monitoring
- commissioning checklists
- requirements-management systems

Extensions should preserve the separation between analysis, simulation, verification evidence, control authorization and physical execution.

## Example applications

F71 can serve as a reference architecture for:

- robotic assembly cells
- machine tending
- palletizing
- packaging
- material handling
- welding-cell planning
- inspection cells
- pick-and-place systems
- vision-guided robotics
- collaborative-application analysis
- robotic manufacturing research

Real applications require site-specific safety, engineering, regulatory and operational review.

## Design principles

1. Treat the entire robot cell as the system, not only the robot arm.
2. Make requirements, interfaces and hazards traceable.
3. Use simulation as evidence, not as automatic permission for physical execution.
4. Treat perception uncertainty as a control-system input.
5. Verify safety functions independently from normal control logic.
6. Define safe states and fault recovery before commissioning.
7. Reassess evidence after material hardware, software or process changes.
8. Integrate cybersecurity with safety and reliability.
9. Fail closed when critical engineering evidence is missing.
10. Keep physical execution and safety authority with qualified humans and controlled industrial systems.

## Documentation

Additional architecture documentation is available under `docs/`, including `docs/ARCHITECTURE.md`.

## Citation and reuse

Use the repository metadata and citation information supplied by the project when referencing this implementation. The repository can be studied, cited, adapted and extended subject to its license terms.

## Responsible use

Use F71 as an industrial robotics engineering, simulation and multi-agent governance reference. Validate robot models, geometry, motion, perception, interfaces, safety functions, cybersecurity, commissioning procedures and lifecycle assumptions against the actual industrial installation before deployment. Final safety, commissioning and physical-operation authority remains with appropriately qualified and authorized humans.