# Week 4 — 26 August – 1 September 2026

Phase 1 complete: status mirroring, finalizers, SDK split, lab testing.

## Status mirroring

`feat(translation): data-driven status mirroring + schema hardening` — the mapping schema
now describes how DPF child status flows *back* onto the OPI parent, so status is mapping
data like everything else rather than controller code. Extended `pkg/mapping/spec.go`,
`engine.go` and `cel.go`, reworked `translation_controller.go` around it, documented the
rules in `docs/mapping-spec.md`, updated both mapping YAMLs.

## Finalizer cleanup (Track B)

`feat(translation): finalizer cleanup for annotation-tracked children` — the controller
takes a finalizer on the OPI object and, on delete, garbage-collects the DPF children it
created, **including children in other namespaces**, where owner references cannot reach.

## SDK split + Lifecycle Manager

`refactor(sdk): publish pkg/translation, add Lifecycle Manager, regen RBAC` — moved the
translation controllers out of `internal/controller` into an importable `pkg/translation`,
added `pkg/lifecycle/lifecycle_controller.go`, wired both into `cmd/main.go`, regenerated
RBAC.

## Upstream (opiproject/dpu-operator)

`docs(upstream): add ServiceFunctionChain CRD status patch` — the status subresource the
mirroring depends on, prepared as `upstream-sfc-status.patch` against `opiproject/dpu-operator`.

## Testing

**Local unit** — `status_merge_test.go`, `finalizer_test.go`, expanded
`translation_controller_test.go` and new mapping engine cases; roughly 900 lines of test
added alongside the feature work. `make test` and `make lint` green.

**Local conformance** — new envtest suite under `test/conformance/` that applies real CRDs
and asserts the emitted DPF objects. This caught and fixed CRD validity problems in both
mapping files. Added a cross-namespace `ServiceFunctionChain` fixture to cover the Track B
cleanup path.

**Local e2e (kind)** — applied a `DataProcessingUnit` and a `ServiceFunctionChain`,
confirmed one `DPUService` per Helm chart network function, confirmed child status
appeared on the OPI parent status, then deleted the parents and confirmed every child was
removed and the finalizer released.

**Lab** — full cycle on the lab cluster with the real BlueField, VSP in `--pci` mode:
create → provision → status mirrored back → delete → clean. No orphaned
`DPUDevice` / `BFB` / `DPUService` objects left behind.

**Blockers:** status mirroring depends on the upstream `ServiceFunctionChain` status
subresource; carried locally as `upstream-sfc-status.patch` until it lands.

**Next:** get the upstream status patch merged, start Phase 2.
