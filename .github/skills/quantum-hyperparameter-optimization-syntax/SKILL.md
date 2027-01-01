---
name: quantum-hyperparameter-optimization-syntax
description: Use when working on this repository’s Q# hyperparameter-optimization syntax-validation consumer configuration, documentation, or CI workflow.
---

# Q# hyperparameter-optimization syntax consumer

Use this skill for the consumer repository `photon-atom-bot/quantum-hyperparameter-optimization-syntax`. Its documented purpose is syntax-only validation of Q# hyperparameter-optimization code in the Windows AI Quantum Agent through a reusable upstream validation suite. The README identifies the upstream source as `WINDOWS-AI-QUANTUM-AGENT/AutoML/hpo/HyperparameterOpt.qs` at commit `bf25df1e61db9e29b8a08de8ca78ecb061bc93a9`. Treat those as documented references, not permission to modify or audit the upstream repository.

## Workflow

1. Read this repository’s README and the specific consumer workflow or documentation relevant to the request. Keep investigation shallow and task-focused; do not conduct a broad code audit.
2. Identify whether the requested change belongs in this consumer repository or in the upstream reusable suite/source. Make consumer-side changes here; if the requested behavior requires upstream work, explain that boundary and identify the documented upstream location.
3. Preserve the syntax-only contract. The README describes an intended QDK load/compile check in an isolated project; verify whether that check is actually available and configured before relying on it. Do not treat planned validation as implemented or passing.
4. Make the smallest focused change, keeping workflow triggers and suite references consistent with repository documentation. The README says the caller is restricted to `workflow_dispatch`, describes `@main` as provisional pending publication of the suite version with 15 IDs, and notes that modules still need Actions runs after the updated suite is published. Confirm current files before changing these documented details.
5. Review the diff and report the exact files changed, the checks performed and their outcomes, and any unavailable or pending validation.

## Boundaries and safe verification

- Validation here is syntactic/static only. Loading or compiling Q# does not establish that operations were executed, that quantum results are correct, or that Azure Quantum, a QPU, or other hardware works. Never claim those outcomes from a syntax check.
- Prefer inspection, diff checks, and any explicitly documented syntax/static validation that is available in the repository. Do not dispatch Actions or trigger external workflows unless the user asks for that action.
- Do not add runtime execution, quantum experiments, cloud submissions, or hardware tests as a substitute for syntax validation.
- This consumer is not documented as a benchmark suite. For benchmark or performance requests, first clarify the desired measurement and obtain explicit authorization before proposing or running expensive workloads. Avoid hardware-affecting workloads unless explicitly requested.
- Do not invent APIs, workflow capabilities, test status, or suite-release status. Distinguish what the README documents from what you verified in current repository files.

## Reporting

State whether the evidence is from documentation, static inspection, or a syntax/static check. Name the command or workflow only if it was actually run, summarize its result accurately, and call out constraints such as a provisional suite reference, unpublished upstream update, or unrun Actions validation. Make no runtime or hardware-validation claims.

## Zenith Training and Brainwave Inference Context

- Perform model training locally in the configured Zenith environment. Project Brainwave is an FPGA target for inference with an already-trained model; it is not a training accelerator.
- Keep training, model conversion/compatibility, and inference/deployment as separate stages. Treat Brainwave as a possible inference destination only after training has produced an identified artifact.
- Do not assume a Zenith runner, hardware details, commands, data or artifact paths, resource limits, Brainwave model format, compiler/runtime, endpoint, service, or credentials. Follow only configuration documented in the project or explicitly supplied by the user; identify missing requirements instead of guessing.
- Do not start or resume training, consume compute, incur costs, deploy, or invoke inference unless explicitly requested and the relevant authorized configuration is available. Do not claim target compatibility or successful execution without validation evidence.
- Protect datasets, checkpoints, model artifacts, and credentials; keep them in authorized locations, preserve existing outputs, and respect applicable data/model licenses and approvals.
