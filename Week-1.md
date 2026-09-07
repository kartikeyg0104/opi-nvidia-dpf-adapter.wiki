# Week 1 — 5–11 August 2026

Environment setup, repo prerequisites.

## Setup

Cloned `opiproject/dpu-operator`, `NVIDIA/doca-platform` and the lab repo. Installed the
toolchain from the project prerequisites: Go 1.24.6+, Docker 17.03+, kubectl v1.11.3+,
kubebuilder, kustomize, controller-gen, golangci-lint, kind.

## Prerequisites read

- `opiproject/dpu-operator` — the OPI CRDs (`DataProcessingUnit`, `ServiceFunctionChain`), the DPU
  daemon, and how the Intel and Marvell VSPs attach over the vendor-plugin unix socket.
- `doca-platform` — the DPF object model (`DPUDevice`, `DPUFlavor`, `BFB`, `DPU`,
  `DPUService`) and the provisioning flow.
- `opi-nvidia-bridge` — the precedent for keeping vendor-specific code out of tree.

## Design constraint

Two things fell out of the reading and shaped everything after:

1. NVIDIA-specific code lives in its own companion repo, not in-tree in `dpu-operator`.
2. The OPI→DPF field mapping is **data**, not a `switch obj.GetKind()` with hardcoded
   struct copies.

## Verified

kind cluster up, OPI and DPF CRDs installing cleanly into it.

**Blockers:** none.

**Next:** Phase 0 — scaffold the adapter, build the mapping interpreter.
