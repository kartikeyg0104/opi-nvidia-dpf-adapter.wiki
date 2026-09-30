# Week 8 — 23–29 September 2026

Phase 2 core Go: the discovery pipeline becomes multi-vendor end to end.

## The gap this closed

Phase 2's claim was that adding a vendor is a data change. That was true of the
translation engine and false of the pipeline feeding it. `pkg/discovery` had a
single line — `if vendor != NVIDIAVendorID { continue }` — so an AMD card was
invisible to `cmd/vsp`, and the serial annotation the mapping requires was never
stamped. Three commits closed it, in the order the failures actually appeared.

## Multi-vendor PCI enumeration

`feat(discovery): enable multi-vendor PCI enumeration for AMD and Marvell`
(`e0cf777`) — added `AMDVendorID` (`0x1dd8`) and `MarvellVendorID` (`0x177d`)
alongside `NVIDIAVendorID`, and replaced the single vendor comparison with a
`supportedVendors` table mapping vendor ID to `{name, device IDs, product names}`.

**Vendor alone is not a safe match.** The AMD DSC2-100 exposes four PCI
*bridges* under the same `0x1dd8` vendor ID — an Elba upstream port and three
virtual downstream ports — alongside its Ethernet and management controllers.
A bridge carries no VPD serial, and `readSerial` treats an unreadable serial as
a hard error that aborts the whole scan, deliberately, because hardware identity
must never be invented. A naive vendor-only match would therefore have killed
enumeration for every card on the machine, including the NVIDIA one — while
passing every test in the suite.

AMD and Marvell now match on known device IDs; NVIDIA keeps its fallback, so
existing behaviour is unchanged. Device IDs are sourced, not guessed:

```
0x1dd8:1002  DSC Ethernet Controller
0x1dd8:1004  DSC Management Controller
0x177d:b900  MrvlHostDeviceID  \ openshift/dpu-operator
0x177d:a0f7  MrvlDPUdeviceID   / internal/platform/marvell-dpu.go
```

## Vendor-aware annotation keys

`feat(discovery): make serial number annotation key vendor-aware` (`5065015`),
then `feat(discovery): make firmware annotations and mock mode vendor-aware`
(`907856a`).

Enumeration alone was not enough. The annotator still wrote one hardcoded key,
so an AMD card was discovered and then stamped under
`provisioning.dpu.nvidia.com/serial-number` — which `amd-dsc200.yaml` never
reads. Discovery succeeded and translation still failed.

`AnnotationsFor(vendorID)` now returns the whole key set, chosen by the hardware
that was found:

| concept | NVIDIA | AMD |
|---|---|---|
| Serial | `provisioning.dpu.nvidia.com/serial-number` | `dpu.amd.com/serial-number` |
| FirmwareURL | `dpu.nvidia.com/bfb-url` | `dpu.amd.com/firmware-url` |
| Flavor | `dpu.nvidia.com/flavor` | `dpu.amd.com/profile` |
| FirmwareName | `dpu.nvidia.com/bfb` | `dpu.amd.com/firmware` |

Fixing only the serial would have moved the failure rather than removed it —
`dpu.amd.com/firmware-url` is `required: true` in the AMD mapping too. There is
deliberately **no fallback** to the NVIDIA keys: an unknown vendor fails the
reconcile with the vendor id in the message rather than quietly mislabelling the
card, which is the failure mode the change exists to remove. Marvell's keys are
reserved, not wired — no mapping document reads them yet.

## Mock mode can rehearse any vendor

`StaticDevice` now takes the vendor explicitly, and `cmd/vsp` gained
`--vendor=nvidia|amd|marvell|0x1dd8`, so the AMD annotation path can be exercised
on a laptop with no card on the bus. `--firmware-url` and `--firmware-name`
replace `--bfb-url` and `--bfb-name`, which keep working as deprecated aliases so
the existing daemonset and the documented README invocation are unaffected.

## Testing

**Unit** — 35 Go test functions across six packages. New coverage: an AMD card
found by VPD serial, AMD bridges skipped without failing the scan, a Marvell
card, and a mixed NVIDIA/AMD/Marvell/Intel bus where each supported card is found
exactly once and named by its own vendor.

**Invariant** — `TestMappingYAMLsMatchVendorAnnotationKeys` checks both
directions: each mapping reads all four of its own vendor's keys and none of
another vendor's. This bug class broke twice, silently, because a missing
annotation reads as an empty string — no error, no crash, just a field that never
fills in. `TestMarvellKeysAreStillUnused` fails if a Marvell mapping ever lands
without being added to that table.

**Mutation-tested** — every new behaviour was verified by breaking it and
confirming a test goes red. Giving AMD a vendor-only fallback reproduces the real
failure exactly: `AMD Pensando device 0000:17:00.0: no serial in serial, vpd, or
config DSN`. One mutation also exposed that the deprecated `--bfb-url` fallback
had no test at all — the whole suite stayed green while `DPU_BFB_URL` was
silently dropped — so `firstNonEmpty` was extracted and covered.

**Verified by running the binary** — `--vendor=amd` reports
`{"vendorID": "0x1dd8", "product": "Pensando DSC"}`, `--vendor=marvell` reports
`0x177d`, and an unsupported vendor fails fast. `go vet ./...` clean,
`go test ./...` green, lint at its pre-existing baseline.

## Presentation material

Built a technical deep-dive deck for maintainer review covering the unmodified
DPU Operator, the Phase 1 adapter and this Phase 2 Go work — four architecture
diagrams, real generated YAML and line-level code references — plus a speaker
script and a terminology guide to present it from.

**Blockers:** unchanged and external — the **official AMD DSC Operator bundle**.
The AMD CRDs under `test/conformance/crds/amd/` remain stubs we authored. The Go
path needs no further change once real schemas land.

**Next:** the `status.when:` engine gate that closes the condition-ownership gap
(two mappings cannot share a `Ready` condition today), and live hardware
validation when the bundle arrives.
