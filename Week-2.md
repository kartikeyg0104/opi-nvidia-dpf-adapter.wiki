# Week 2 — 12–18 August 2026

Phase 0, first half: adapter scaffold, mapping engine, mock VSP.

## Scaffold

`feat: scaffold NVIDIA OPI-to-DPF translation adapter` — ~4.5k lines. Kubebuilder layout,
`cmd/main.go` manager entry, RBAC, manager/metrics/network-policy kustomize bases,
Dockerfile, Makefile, devcontainer, and CI workflows for lint, unit test and e2e.

## Mapping engine

`pkg/mapping/` — `spec.go` (the `FieldMapping` schema), `load.go` (loads
`config/mappings/*.yaml`), `path.go` (JSONPath), `cel.go` (CEL), `engine.go` (the
interpreter). Mappings are read at runtime; there are no per-kind code paths.

| File | Watches | Emits |
|---|---|---|
| `config/mappings/dataprocessingunit.yaml` | `DataProcessingUnit` | `DPUDevice`, `DPUFlavor`, `BFB`, `DPU` |
| `config/mappings/servicefunctionchain.yaml` | `ServiceFunctionChain` | `DPUService` per `networkFunctions[].chart` |

## Mock VSP

`cmd/vsp` plus `pkg/discovery/` — `annotator.go` stamps
`provisioning.dpu.nvidia.com/serial-number` onto the OPI object, `mock.go` fakes a
BlueField so the flow runs with no card on the PCI bus. Hardware identity is never
invented by the translator; it is read from annotations.

## Upstream (opiproject/dpu-operator)

`feat(api): allow ServiceFunctionChain network functions to specify a Helm chart`, then
`chore(vendor): refresh vendored dpu-operator API after HelmChartSource`.

## Fixes

Generate the mappings ConfigMap inside its own kustomize root · skip `kustomization.yaml`
when loading `FieldMapping` docs · golangci-lint on the mapping tests and the SSA path.

## Testing

- `go test ./pkg/mapping/ -count=1` — the interpreter runs with no cluster, which keeps
  the loop fast.
- Unit tests for `pkg/discovery` annotator.
- envtest suite (`internal/controller/suite_test.go`) green.
- `make lint-fix && make test` clean.

**Blockers:** no BlueField available yet — hence the mock VSP first.

**Next:** finish Phase 0 — real hardware enumeration, vendor-plugin gRPC surface.
