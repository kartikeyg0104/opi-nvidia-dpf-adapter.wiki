Welcome to the opi-nvidia-dpf-adapter wiki!

# OPI → DPF translation adapter for the DPU Operator

OPI LFX mentorship project. Building `opi-nvidia-dpf-adapter`, an NVIDIA companion
operator that translates OPI objects (`DataProcessingUnit`, `ServiceFunctionChain`)
into DPF objects (`DPUDevice`, `DPUFlavor`, `BFB`, `DPU`, `DPUService`), plus the
upstream `opiproject/dpu-operator` API changes it needs.

Work is logged week-wise to track progress.

## Weekly updates

- [Week 1](Week-1) — environment setup, repo prerequisites
- [Week 2](Week-2) — Phase 0 half: adapter scaffold, mapping engine, mock VSP
- [Week 3](Week-3) — Phase 0 complete: sysfs PCI serials, VSP gRPC, lab testing
- [Week 4](Week-4) — Phase 1 complete: status mirroring, finalizers, SDK split, lab testing
- [Week 5](Week-5) — stabilization: Phase 0 and Phase 1 re-validated locally
- [Week 6](Week-6) — Phase 2 planning: multi-vendor architecture, AMD Pensando chosen
- [Week 7](Week-7) — Phase 1 live on DH2; Phase 2 mapping + multi-vendor conformance
- [Week 8](Week-8) — Phase 2 core Go: multi-vendor PCI enumeration and vendor-aware annotations
- [Week 9](Week-9) — architecture review: single-writer status model, vendor scaffold
- [Week 10](Week-10) — version-skew reporting; all four conformance dimensions gated
- [Week 11](Week-11) — ownership gate, RBAC generated from mappings, machine-readable spec
- [Week 12](Week-12) — Lifecycle Manager: pin, claim, observe; no live Helm uninstall

## Deep dives

- [Mapping spec](Mapping-spec) — why the OPI→DPF mapping is data, not code
- [Lifecycle Manager](Lifecycle-Manager) — install/claim/observe, and who writes which condition

## Upstream changes

`ServiceFunctionChain` Helm chart source · vendored API refresh · bundle CRD sync ·
SFC status subresource patch (`upstream-sfc-status.patch`)

## Hardware

NVIDIA BlueField on the OPI lab host · Go 1.26.10 · DPF v26.4.0 · kind for local e2e
