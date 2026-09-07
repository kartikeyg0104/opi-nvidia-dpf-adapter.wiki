# Week 3 — 19–25 August 2026

Phase 0 complete: sysfs PCI serials, VSP gRPC, lab testing.

## Real hardware enumeration

`feat: enumerate BlueField serials from mocked sysfs PCI` — `pkg/discovery/pci.go` walks
the PCI bus, identifies BlueField devices and reads the serial from sysfs instead of
taking it as a flag. The mock stays available for laptop work:

```sh
# mock — no card on the bus
go run ./cmd/vsp --metrics-bind-address=0 \
  --node-name=kind-worker --serial-number=MTEXAMPLE0001 --bfb-url=https://example.invalid/fw.bfb

# real BlueField
go run ./cmd/vsp --metrics-bind-address=0 --pci --node-name="$(hostname)"
```

## Vendor-plugin gRPC surface

`feat: serve dpu-api LifeCycle and GetDevices over the VSP unix socket` —
`pkg/vsp/grpc_server.go` serves `LifeCycle.Init` and `GetDevices` on
`/var/run/dpu-daemon/vendor-plugin/vendor-plugin.sock` (override with `--grpc-socket`),
using generated types from the `dpu-api` module — imported as
`github.com/openshift/dpu-operator/dpu-api`, `replace`d in go.mod to
`github.com/opiproject/dpu-operator/dpu-api`. No protoc in the repo.

This is the seam that makes the adapter look like the Intel and Marvell VSPs to the DPU
daemon — written up in `docs/vsp.md`.

## Upstream (opiproject/dpu-operator)

`chore: sync ServiceFunctionChain CRD into bundle and stable manifests`, so both repos
agree on the schema.

## Testing

**Local unit** — `pkg/discovery/pci_test.go` drives enumeration against a mocked sysfs
tree; `pkg/vsp/grpc_server_test.go` dials the socket and asserts `LifeCycle.Init` /
`GetDevices`. Full `make test` green, lint clean.

**Local e2e (kind)** — installed OPI + DPF CRDs, ran the manager with
`--mapping-dir=config/mappings` and the mock VSP against `kind-worker`, applied
`config/samples/dataprocessingunit.yaml` with **no** serial annotation. Confirmed the VSP
patched `provisioning.dpu.nvidia.com/serial-number` and the translator then emitted
`DPUDevice` + `DPUFlavor` + `BFB` + `DPU`.

**Lab** — same flow on a lab worker with a real BlueField, VSP in `--pci` mode. Confirmed
the sysfs serial matched the card, the daemon connected over the vendor-plugin socket, and
the emitted DPF objects carried real hardware identity rather than the mock value.

**Blockers:** none outstanding.

**Next:** Phase 1 — status flowing back, lifecycle, cleanup.
