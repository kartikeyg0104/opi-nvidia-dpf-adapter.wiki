# Week 9 — 30 September – 6 October 2026

Working the maintainer's architecture review phase by phase. Phase 0 of that
roadmap is now fully met, and Phase 1's vendor template went from convention to
an actual scaffold.

## Reading the review against the repo

The review's TSC roadmap has its own Phase 0/1/2, which are a different axis from
this project's phases. Mapping the existing work onto it showed three of Phase 0's
four requirements were already satisfied — the Hybrid pattern as reference
architecture, companion-repo packaging, and the mapping-as-data requirement. The
fourth was not, and the review says to **merge-block** on it:

> one condition (e.g. `DPFReady`) owned by the translation controller, never
> fighting the per-node daemon's own `Ready` condition

## Phase 0: the single-writer status model

`feat(mapping): reserve the Ready condition to the dpu-operator daemon`
(`fc69994`)

The conflict was live, not theoretical. Upstream writes `Ready` on the very same
`DataProcessingUnit` this adapter does — seeded `False/Initializing` at
`internal/platform/vendordetector.go`, then kept current from plugin-init plus
VSP ping in `internal/daemon/daemon.go`, both via `plugin.ReadyConditionType`.
Our mappings wrote `Ready` too, and the controller upserts conditions **by type**,
so the two overwrote each other on every reconcile.

The visible symptom was worse than a write loop. A mapping's `status:` block has
no `when` guard, so the DPF mapping still evaluated its readiness roll-up on an
AMD card — over *zero* children — and parked `Ready=False` there. `Ready` is also
the CRD's printer column, so **`kubectl get dpu` reported False for a healthy
DSC2-100.**

`Ready` is now reserved. Each mapping owns one vendor-scoped condition:
`DPFReady` for the two NVIDIA mappings, `DSCReady` as the AMD mapping already
did. The printer column is left to the daemon, uncontested.

This supersedes last week's plan of a `status.when:` engine gate. That would have
let both vendors keep writing a shared `Ready` by skipping the roll-up when the
guard was false. Reserving the type is simpler, needs no engine change, and fixes
the printer-column defect as a side effect rather than only the write race. The
`status.when:` gate is still worth having for the residual noise — an AMD card
picks up a `DPFReady=False` from a mapping that owns nothing on it — but that is
cosmetic now, since nothing reads the other vendor's condition.

**Enforced in three places** rather than written down and hoped for:

- `Spec.Validate` rejects a status condition of type `Ready` case-insensitively,
  so a mapping that breaks the model **fails to load and the controller will not
  start**. That is the actual merge-block.
- An invariant test walks the shipped mapping set and also catches two mappings
  claiming the same condition type on one source kind.
- Conformance asserts the *running* controller leaves `Ready` absent on every
  source — the rule proven as behaviour, not only as schema validation.

## Phase 1: the vendor scaffold

`feat(vendor): scaffold vendor onboarding instead of documenting it` (`d30ea68`)

The review asks to *"promote the Vendor Integration Template from convention to
scaffold — an actual SDK-like skeleton that a new vendor team clones instead of
re-deriving the architecture from scratch."*

Convention had already been tested and found wanting: the AMD port hit three
destination-shape mismatches and one vendor guard that was broken on real
hardware, and nothing in the repo warned about any of it.

Deliberately **not** a Go SDK. The translation controller and the lifecycle
manager are already generic, so a vendor base class would be ceremony.
Onboarding touches five things, four of them data:

| # | What | Data or Go |
|---|---|---|
| 1 | The field mapping | data |
| 2 | The vendor's CRD schemas | data |
| 3 | A conformance case row | Go (test only) |
| 4 | RBAC for the new API group | Go (a marker comment) |
| 5 | PCI enumeration, *if* the VSP must stamp serials | Go (a table entry) |

What shipped:

- **`config/vendor-template/fieldmapping.yaml`** — a *working* mapping for a
  fictional vendor, demonstrating the four things that actually bite: a guard
  using `matches()` against the VPD string rather than `startsWith()` against the
  catalogue name, a nested destination path, an inverted boolean, and an enum
  derived from a bool.
- **`make new-vendor VENDOR=acme GROUP=dpu.acme.com MODEL=A100`** — copies the
  template, creates the CRD directory, and prints the two steps a scaffold cannot
  do for you.
- **`docs/vendor-integration.md`** — the five touchpoints, the four mistakes, and
  what the conformance gate holds a vendor to.

## Testing

A template that merely parses is close to worthless — a team cloning it would
discover at runtime that the CEL does not compile or a required field never
resolves. So nothing here is taken on trust:

- The real loader and the real engine run over the template and assert the
  objects it emits.
- Its vendor guard is asserted to **reject** BlueField and Pensando cards, so a
  scaffold that claimed everything could not ship.
- The generator itself runs into a temp directory, and its output must load,
  translate, and contain no unsubstituted template token.

**That last test paid for itself immediately.** It catches both bugs the
generator actually had: a `Kind` left unreplaced because BSD `sed` has no `\b`,
and a vendor guard whose two alternatives collapsed to `matches('ACME|ACME')`.
Each was re-introduced afterwards to confirm the test fails on it.

Every guard in the Phase 0 work was mutation-tested the same way — dropping the
`Validate` check, reverting a shipped mapping to `Ready`, pointing two mappings
at one condition type, and emitting `Ready` alongside `DPFReady` all fail the
suite.

`go vet ./...` clean, `go test ./...` green.

**Blockers:** unchanged and external — the official AMD DSC Operator bundle. The
AMD CRDs remain authored stubs.

**Next:** the two remaining Phase 1 conformance dimensions. Version-skew
behaviour has no implementation to test yet, and the detection handshake is
covered only as unit tests outside the gate.
