# Week 7 — 16–22 September 2026

Phase 1 live on DH2; Phase 2 mapping and multi-vendor conformance local; AMD schemas blocked.

## Phase 1 — live lab validation

Validated the Phase 1 translation controller live on the DH2 bare-metal host using a
lightweight k3s cluster. Forward emission, status mirroring and finalizer cleanup all
executed correctly against real OPI and DPF CRDs.

## Phase 2 — AMD Pensando mapping

`config/mappings/amd-dsc200.yaml` turns the same OPI `DataProcessingUnit` into the AMD
Pensando DSC object set (`DSCDevice`, `DSCProfile`, `DSCFirmware`, `DSCNodePolicy`) with no
new reconciler and no vendor branch in `pkg/` or `cmd/`.

The AMD target shape is deliberately **not** a rename of the DPF shape, so the suite
exercises the engine rather than a naming convention:

| Translation | DPF | AMD |
|---|---|---|
| flat string → nested object | `BFB.spec.url` | `DSCFirmware.spec.image.url` |
| name string → object ref | `DPU.spec.dpuDeviceName` | `DSCNodePolicy.spec.deviceRef.name` |
| inverted boolean | `nodeEffect.noEffect: true` | `drain.enabled: false` |
| derived enum | hardcoded `dpuMode: dpu` | `spec.isDpuSide ? 'dpu' : 'smartnic'` |

## Vendor routing

Both mappings watch `DataProcessingUnit`, so `cmd/main.go` starts a controller for each and
every DPU is reconciled by both. Each emit carries a `when` guard keyed on
`spec.dpuProductName`. The DPF guard defaults to BlueField when the field is unset, keeping
it the incumbent for existing CRs.

## The guard bug only real hardware exposed

The card's PCI VPD Product Name on the lab host is the full marketing string
`Pensando DSC2-100 100G 2p QSFP56 DPU` — which does **not** start with `DSC`, it starts
with `Pensando`. The original `startsWith('DSC')` guard evaluated false against the real
card: the mapping would have emitted nothing, silently, while passing every local test that
used the tidy `DSC2-100` form.

Fixed to `matches('DSC|Pensando')`, which accepts both the raw VPD string and a normalised
product name and matches no DPF product. Covered by a regression test — reverting the guard
fails the suite. This is the class of defect a stub schema structurally cannot catch.

## Testing

**Conformance** — added a vendor case row asserting owner refs, the exact translated field
values and mirrored readiness, plus a `Multi-vendor isolation` spec that runs both mappings
over both a DSC2-100 and a BlueField-3 and asserts neither source produced the other's
objects. The suite now derives its scheme from the loaded mappings, so a third vendor needs
a mapping, its CRDs and a case row — no further Go.

**Mutation-checked** — reverting the vendor guard, mis-nesting the firmware URL, or changing
a literal each make the suite fail, so the new coverage genuinely bites.

**Lab (read-only)** — harvested the AMD host with `hack/fetch-amd-crds.sh`. Hardware
confirmed against the lab docs: PowerEdge R650, Pensando DSC2 Elba, PCI `0x1dd8:0x1002`,
firmware `1.46.0-E-28`, serial read off VPD as expected. Nothing installed or changed
on the host.

## Infrastructure fix

The lab VPN has a path-MTU blackhole below its 1399 MTU. The default post-quantum KEX reply
is large enough to be dropped, so `ssh` hangs at `SSH2_MSG_KEX_ECDH_REPLY` with no error.
Pinning `KexAlgorithms curve25519-sha256` resolves it; `hack/fetch-amd-crds.sh` sets it
automatically, and it will matter again for `scp` when staging binaries to the lab.

## Known gap

The controller upserts status conditions by type, so two mappings on one source cannot share
`Ready`; AMD mirrors `DSCReady` instead. Emission isolation is clean and tested, but *status*
isolation is not — a healthy AMD card still carries a stable but misleading `Ready=False`
from the DPF mapping, which is what the CRD's printer column surfaces. Fixing it needs a
`status.when:` gate in the engine (~10 lines), deliberately not taken so the "a vendor port
is pure data" claim stays honest.

**Blockers:** two, independent of each other.

1. **No AMD schemas to validate against.** The AMD lab host has no Kubernetes, no container
   runtime and no AMD operator software. The CRDs under `test/conformance/crds/amd/` are
   therefore **stubs we authored**, marked `opi.nvidia.com/stub: "true"`. Phase 2 live
   validation is held until the official AMD DSC Operator bundle is sourced — deploying our
   own stub schemas and calling it hardware validation would not be a real test.
2. **`pkg/discovery/pci.go` cannot enumerate the DSC.** It filters on PCI vendor `0x15b3`
   (NVIDIA), so `cmd/vsp` cannot see a `0x1dd8` card and cannot stamp the serial annotation
   the mapping requires. Unlike the mapping, this is core Go, and it is the real prerequisite
   for a hands-off live run.

**Next:** source the AMD DSC Operator bundle, swap the stubs for real schemas, reconcile the
mapping against them, then run the live end-to-end. Separately, decide whether to take the
`status.when:` engine change and multi-vendor PCI enumeration.
