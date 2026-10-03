# Week 10 — 7–13 October 2026

Closing the last two Phase 1 conformance dimensions. The gate now covers all
four the architecture review names.

## Where the gate stood

The review asks for a conformance suite as a CI merge gate covering four
dimensions: detection handshake, status-mirroring correctness, cleanup-on-delete,
and version-skew behaviour. Two were already gated. Of the other two:

- the **detection handshake** was tested, but only as `pkg/vsp` unit tests
  *outside* the gate — so a vendor adapter could pass conformance while failing
  the handshake the daemon actually performs
- **version-skew behaviour** had no implementation at all, so there was nothing
  to test

## Why version skew is worth its own dimension

The adapter writes the vendor operator's CRs, which makes that operator's API a
hard dependency. A release that renames a field or bumps a CRD version turns
every translation into a silent no-op or an apply error — and the only symptom is
objects that never become ready. That is an afternoon of debugging unless the
adapter says so out loud.

`feat(lifecycle): report vendor-operator version skew, and close the two open
conformance dimensions` (`b444f3b`)

`pkg/lifecycle/version.go` pins a half-open supported window per vendor —
half-open because the useful statement is "tested up to, but not including, the
next major" — and classifies the installed version against it:

| Classification | Condition | Meaning |
|---|---|---|
| `Supported` | `True` | inside the window |
| `TooOld` | `False` | predates it; expect fields this adapter writes to be missing |
| `TooNew` | `False` | postdates it; the CRD schema may have moved |
| `Unknown` | `Unknown` | no version determinable, or it did not parse |
| `Unpinned` | `Unknown` | the vendor has no declared window |

Only a definite mismatch is `False`. "Could not determine the version" and "no
window pinned for this vendor" are `Unknown`, because reporting those as failures
would train operators to ignore the condition.

The result is published as `VendorOperatorSupported` on `DpuOperatorConfig` —
**not** `Ready`. The daemon owns `Ready` there too, and it is that CRD's printer
column, so this is the same single-writer rule Week 9 enforced for mappings,
applied to the lifecycle manager.

## The bug the dimension found

Asserting this against a real apiserver rather than a fake client paid for itself
on the first run: **the reporting was unreachable on a real cluster.**

The lifecycle manager read the requested vendor from `spec.vendor`. The upstream
`DpuOperatorConfig` CRD does not define that field, so the apiserver **prunes
it** — `vendor` always resolved empty, the reconcile short-circuited, and no skew
was ever reported. A fake client keeps whatever it is handed and would have
shown green all day.

Fixed with an annotation fallback, `spec.vendor` keeping precedence for the day
upstream adds the field:

```yaml
metadata:
  annotations:
    lifecycle.opi.nvidia.com/vendor: nvidia
    lifecycle.opi.nvidia.com/vendor-operator-version: v25.4.0
```

## Detection handshake in the gate

Now run per vendor — NVIDIA, AMD and Marvell — off the same enumerator
abstraction the real VSP uses, so the seam is proven vendor-independent rather
than NVIDIA-shaped. Each vendor asserts `Init` returns an address the daemon can
dial, `GetDevices` reports the card under its PCI address with the serial as its
ID, the OPI-API surface agrees with the dpu-api surface about which devices
exist, the network-function add/delete calls are acknowledged, and the server
shuts down cleanly on context cancel.

## What mutation testing changed about the design

Two findings, both worth recording because the tests looked fine until they were
attacked:

**The stability test could not fail.** Deleting `lastTransitionTime` preservation
entirely left it green, because RFC3339 is second-precision and both reconciles
stamped an identical string — the behaviour simply was not observable.
`LifecycleManager.Now` is now injectable and the test advances a fake clock.

**A whole branch was never exercised.** An unchanged reconcile returns *before*
touching the condition, so it proved nothing about timestamp handling. The branch
that matters is status staying the same while the reason changes — `Unknown`/
`Unknown` becoming `Unknown`/`Unpinned` — which needed its own case.

Every new guard was then mutation-tested: dropping the annotation fallback,
dropping timestamp preservation, appending instead of upserting by type, and
claiming the daemon's `Ready` condition each fail the suite.

Also fixed a race in the new handshake harness — `grpc.NewClient` is lazy and
succeeds whether or not anything is listening, so the first RPC got
`ECONNREFUSED`. It now waits on the socket file, as `pkg/vsp` already did.

## Testing

**54 Go test functions** across 9 packages, up from 35 last week.

**14 conformance specs**, all green, covering per-vendor translation and status
mirroring, cleanup-on-delete with annotation-tracked cross-namespace children,
multi-vendor isolation, the detection handshake for three vendors, and five
version-skew classifications.

RBAC regenerated — the lifecycle manager now writes
`dpuoperatorconfigs/status`. `go vet ./...` clean, `go test ./...` green.

**Blockers:** unchanged and external — the official AMD DSC Operator bundle.

**Next:** Phase 1's third item is a governance motion rather than code — ratifying
the mapping-spec format and conformance suite as an OPI subproject, so the
contract is cross-community instead of tribal knowledge in one vendor's PR
history. On the code side, the remaining known gap is the `status.when:` engine
gate for the residual cross-vendor condition noise, and live hardware validation
when the AMD bundle arrives.
