# Deep dive — Lifecycle Manager

The translator turns OPI objects into DPF objects. The Lifecycle Manager
does not. It watches `DpuOperatorConfig` and answers three questions:

1. Is this vendor in the supported window?
2. Is the vendor operator present, and may this adapter claim it?
3. Are the NVIDIA DPU objects stalled in a reboot that this adapter
   must **not** run?

Contract in the repo: `docs/hybrid-integration-design.md`,
`config/versions.yaml`, `config/condition-writers.yaml`.

## Writers

`Ready` is reserved for the DPU daemon. Two writers on that name flap
the printer column.

| Object | Type | Writer |
|---|---|---|
| DataProcessingUnit | `Ready` | daemon |
| DataProcessingUnit | `DPFReady` / `DSCReady` | mapping |
| ServiceFunctionChain | `DPFReady` | mapping |
| DpuOperatorConfig | `Ready` | daemon |
| DpuOperatorConfig | `VendorOperatorSupported` | lifecycle |
| DpuOperatorConfig | `VendorOperatorReady` | lifecycle |
| DpuOperatorConfig | `VendorOperatorCleanup` | lifecycle |
| DpuOperatorConfig | `VendorDPUReady` | lifecycle |

## Install path

```
ParseIntent → RejectInstallOverrides → version policy →
dependency check → Helm / OLM / DetectingInstaller → readiness
```

Enablement is `spec.vendor: nvidia|amd` (enum) or annotation
`lifecycle.opi.nvidia.com/vendor`. `spec.vendor` wins.

Helm pin is `dpf-operator` v26.4.0 from the NGC doca chart repo, namespace
`dpf-operator-system`. The Helm Go SDK is not a dependency.
`SecretHelmClient` reads `sh.helm.release.v1.*` Secrets.
`ClusterHelmClient` mutates only a probe release. The live name
`dpf-operator` is refused.

`lifecycle.opi.nvidia.com/adopt-existing=true|pin` is the explicit
consent to stamp adapter ownership on a release that already matches
the pin. Empty means leave `owner=helm` unmanaged.

Missing Helm and OLM → `DetectingInstaller` (REST mapping only). OLM
never creates a Subscription. Latest DPF 26.4 docs publish Helm only.

## Cleanup

Delete the Helm release only when ownership is `controller` (or adopted
with `delete-owned`) **and**
`lifecycle.opi.nvidia.com/removal-policy=delete-owned`. External or
malformed labels preserve the release. Shared CRDs and dataplane stay.
`make undeploy` removes this adapter. It does not helm-uninstall DPF.

## DPU observe

`ObserveNVIDIADPUs` lists NVIDIA DPU objects. It does not patch them
and does not exec firmware reset. Requeue is 5s while
`!Ready` or pending NVCONFIG / `host-power-cycle-required`.
`VendorDPUReady=False` reason `Rebooting` is an observation, not an
install failure.

Flavor `spec.nvconfig` defaults to official DPF 26.4.0 HBN values
(`PF_TOTAL_SF=20`, `PF_SF_BAR_SIZE=10`). Annotations
`dpu.nvidia.com/pf-total-sf` and `dpu.nvidia.com/pf-sf-bar-size`
override. `"0"` falls back so the mapping cannot emit a flavor that
queues SF 32→0 / 8→0.

`DPFReady` is true when every emitted DPF object has a `Ready`
condition **or** `status.phase == Ready`. NVIDIA DPU does not publish
`type=Ready`.

## What this page is not

A runbook for lab SSH, firmware reset, or installing the AMD stub
CRDs on BlueField. Those stay out of this public wiki.
