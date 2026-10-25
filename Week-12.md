# Week 12 — 22–28 October 2026

Updated 25 October 2026.

The Lifecycle Manager ships. Translation already watched OPI objects and
emitted DPF children. What was missing was the controller that decides
whether the vendor stack is installed, owned, and healthy — and that
writes that on `DpuOperatorConfig` without touching `Ready`.

Work is on branch `LifecycleManager`
([PR #9](https://github.com/kartikeyg0104/opi-nvidia-dpf-adapter/pull/9)).

## 1. Pin the APIs that LCM and translation share

`feat(schema): pin v26.4 APIs, constrain spec.vendor, and write SFC DPFReady`
(`9cacc74`)

The hybrid contract is now machine-checkable in `config/versions.yaml`:

| API | Pin |
|---|---|
| Kubernetes | v1.36.4 (modules v0.36.0) |
| OPI | `config.openshift.io/v1` @ unmerged [opiproject/dpu-operator#6](https://github.com/opiproject/dpu-operator/pull/6) |
| NVIDIA DPF | **v26.4.0**, support window **[v26.4.0, v27.0.0)** |
| AMD Helm / DPF OLM | unpublished — detect only |

`DpuOperatorConfig.spec.vendor` is enum `nvidia|amd`. A path, URL, or
free-form token is `UnknownVendor`. ServiceFunctionChain now persists
`status.conditions` so the translator can write `DPFReady` the same way
the DPU mapping does. AMD stub CRDs stay off a BlueField host.

## 2. EnsureInstalled, without a Helm SDK and without touching the live pin

`Ship the Lifecycle Manager for NVIDIA DPF observe, claim, and DPU reporting`
(`95b08ee`)

`pkg/lifecycle` runs intent → preflight → safe config → dependency check
→ installer → readiness. Helm settings come only from
`DefaultInstallConfig` (chart `dpf-operator` @ `v26.4.0`, NGC doca repo,
namespace `dpf-operator-system`). Chart URLs and `--set` on the object
are `InvalidConfig`.

`helm.sh/helm/v3` is not imported — that module would pull a Kubernetes
client older than v0.36.0. `SecretHelmClient` reads Helm v3 Secrets.
`ClusterHelmClient` can mutate a **dedicated probe** release
(`opi-lcm-probe`). The live name `dpf-operator` is refused unless
mutation is configured **and** the release is owned by this adapter, or
`lifecycle.opi.nvidia.com/adopt-existing` is set on the exact pin.

Missing Helm or OLM storage falls back to `DetectingInstaller`. OLM is
observe-only: if `operators.coreos.com` exists, version is read from the
CSV. The adapter never creates a Subscription. AMD has no published DSC
operator chart, so Helm/OLM return `ErrNoVendorChart` and the chain
detects `DSCDevice` when present.

One worker, `--leader-elect` default true, `RetryOnConflict` on status
and claim. Claim locks are separate from the default release locks so a
nested acquire cannot deadlock.

### Conditions the LCM owns

`Ready` stays with the DPU daemon. The LCM writes four other names:

| Type | Meaning |
|---|---|
| `VendorOperatorSupported` | version window / vendor / config |
| `VendorOperatorReady` | CRDs and controllers are healthy |
| `VendorOperatorCleanup` | uninstall decision |
| `VendorDPUReady` | NVIDIA DPU objects are not stalled in Rebooting |

Cleanup deletes a Helm release only when ownership is `controller` (or
adopted with `delete-owned`) **and**
`lifecycle.opi.nvidia.com/removal-policy=delete-owned`. Helm
`owner=helm` with no adapter claim is treated as external and preserved.
The adapter does not helm-uninstall the live lab DPF.

## 3. Report a reboot. Do not run it.

The observer lists `provisioning.dpu.nvidia.com/DPU`. It does not patch
those objects, power-cycle the host, or exec `mlxfwreset`.

A 39h `Rebooting` on DH2 was a never-started reset, not a slow reboot.
The empty `dpf-default-flavor` queued `PF_TOTAL_SF` 32→0 and
`PF_SF_BAR_SIZE` 8→0 (`host-power-cycle-required=true`). Official DPF
26.4.0 HBN nvconfig is `PF_TOTAL_SF=20`, `PF_SF_BAR_SIZE=10`. The
mapping now emits that pin by default. Annotations
`dpu.nvidia.com/pf-total-sf` and `dpu.nvidia.com/pf-sf-bar-size`
override; `"0"` falls back to 20/10 so the translator cannot emit a
zeroing flavor.

`DPURequeueAfter` is 5s so `VendorDPUReady` tracks DPF without a 30s
dead-time. Pending NVCONFIG (`current→next_boot`) is copied into the
condition message.

NVIDIA DPU publishes `status.phase` and conditions such as `OSInstalled`,
not `type=Ready`. `DPFReady` CEL now treats phase `Ready` as ready.
`OS Installing` / `Initializing` / `Rebooting` stay False.

## 4. Ubuntu CI on the LifecycleManager branch

The first push of PR #9 failed three jobs. They are separate defects:

| Job | Cause | Fix |
|---|---|---|
| Tests | `go mod tidy` promoted `k8s.io/api` to a direct require | commit the tidy (`4bb3ff2`) |
| Lint (1m) | `check-no-lab-details` matched lab IPs / SSH key name / workstation hostname in docs | placeholders (`4bb3ff2`) |
| E2E | manager exited: webhook server started without `tls.crt` | register the validating webhook only when serving certs are mounted (`4bb3ff2`) |
| Lint (3m) | 33 golangci-lint findings in `pkg/lifecycle` (goconst, lll, modernize, unparam, errcheck) | `c949a68` |

After `4bb3ff2`, Tests / E2E / Security were green. After `c949a68`,
`make lint` is 0 issues locally.

## Testing

Lifecycle package: **191** `func Test` (the new surface). Mapping and
translation cover the flavor nvconfig CEL and the DPFReady phase rule.

Caught by breaking the guard on purpose:

| Mutation | Caught by |
|---|---|
| Import `helm.sh/helm/v3` | dependency / client-version pin tests |
| Claim the live `dpf-operator` name from the probe client | ClusterHelm refuse test |
| Nested lock acquire on ClaimRelease | 6-minute deadlock, then `claimReleaseLocks` |
| Emit `PF_TOTAL_SF=0` from annotation `"0"` | flavor nvconfig unit + translation reconcile |
| `DPFReady` require `type=Ready` only | phase=`OS Installing` stays False; phase=`Ready` without a Ready condition is True |
| Register the webhook with no certs | e2e metrics spec: pod Ready=False |
| Leave lab IPs in tracked docs | `check-no-lab-details` |

`go test ./pkg/lifecycle/` green. kind e2e metrics spec green after the
webhook guard. govulncheck exit 0.

## Where the roadmap stands

Phase 0 and Phase 1 **code** items from the architecture review stay
done. This week adds the install/claim/observe half of the hybrid
contract that those phases assumed.

**On DH2:** the manager is running. DPF Helm storage is adopted, not
reinstalled. The BlueField DPU moved off the 39h stall after the flavor
nvconfig matched current firmware (DPF APIs only). Dataplane Pending
pods on the static host-k3s `DPUCluster` (CNI `exec format error`,
flannel vs k3s PodCIDR) are a cluster-layout mismatch, not an LCM bug.

**Not this week.** Proving both gRPC interfaces (OPI + Vendor Init /
GetDevices) with grpcurl against a local socket. Rolling the live
manager image so the new `DPFReady` CEL and `VendorDPUReady` land on
DH2. Taking the mapping spec to the TSC.

**Blockers:** unchanged and external — the official AMD DSC Operator
bundle. Do not apply stub `DSC*` CRDs on BlueField.

See [Lifecycle Manager](Lifecycle-Manager) for the contract in one page.
