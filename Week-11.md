# Week 11 — 14–21 October 2026

Updated 19 October 2026.

Two weeks of work, reported together. Both remaining known gaps are closed: the
cross-vendor status defect, and the last place a vendor port was not pure data.
Onboarding a vendor is now **four touchpoints instead of five**.

## 1. The ownership gate: `status.when`

`feat(mapping): gate status mirroring on ownership with status.when` (`a8634dc`)

Week 9 reserved `Ready` so the two vendor mappings stopped fighting over one
condition. That fixed the write race but left a residual, logged at the time as
a known defect: an AMD card still picked up `DPFReady=False` from a mapping that
owned nothing on it, and a BlueField card picked up `DSCReady`.

The cause is that a mapping's `status:` block had no guard. Even with every
`emit` filtered out by its vendor `when`, the status block still evaluated its
readiness roll-up — **over zero children** — and wrote a False condition onto
the other vendor's object. Objects isolated correctly while status did not.

`StatusMapping.When` is the counterpart to the per-emit guard. When it evaluates
false the engine writes **nothing at all**: not a False condition, and not a
zero-valued status field either.

```yaml
status:
  when: "source.spec.?dpuProductName.orValue('').matches('DSC|Pensando')"
  conditions:
    - type: DSCReady
```

Both vendor mappings carry it, and so does the vendor template, so a cloned
mapping starts correct. `servicefunctionchain.yaml` deliberately does not —
`ServiceFunctionChain` is not a vendor-specific kind, so there is nothing to gate
on.

**On reversing an earlier decision.** This was originally deferred to keep the
Phase 2 claim literal — that adding a vendor needed no Go. That claim stands on
its own record in the Week 7 and 8 commits. Leaving a known reporting defect in
place to protect a talking point was the wrong trade, and the gate is a general
engine feature every vendor benefits from.

The conformance isolation spec asserts **both** directions: neither card carries
the other vendor's condition, *and* each still carries its own — because a gate
that suppressed all mirroring would pass the first assertion on its own.

## 2. RBAC generated from the mappings

`feat(rbac): generate the translation controller's RBAC from the mappings`
(`8e30037`)

`controller-gen` builds the manager ClusterRole from `+kubebuilder:rbac` marker
comments, so a mapping targeting a new API group needed that group added by hand
in `pkg/translation`. It was a comment rather than logic — but it was the worst
kind of thing to leave to a reviewer, because a forgotten group surfaces only at
**runtime**, as an apiserver `Forbidden` error, after translation otherwise looks
completely correct.

`hack/gen-rbac` now derives the markers from the FieldMapping documents into
`pkg/translation/zz_generated_rbac.go`. Nothing in that derivation is a judgement
call — the source kind is read, status-updated and finalized; the emitted targets
are fully managed — which is exactly why it belongs in a generator rather than in
someone's memory.

**The switch is verifiable, not asserted.** With the hand-written markers deleted
and the generated ones in place, `config/rbac/role.yaml` regenerated
**byte-identical**. The generator reproduces exactly what was there, including
the `DSCNodePolicy` → `dscnodepolicies` pluralization that a naive `+ "s"` gets
wrong.

```
make generate-rbac   # regenerate; make manifests now depends on it
make verify-rbac     # fails if a mapping changed without regenerating
```

`make verify-rbac` runs as part of `make lint`, so the generated file cannot go
stale silently.

### Onboarding is now four touchpoints

| # | What | Data or Go |
|---|---|---|
| 1 | The field mapping | data |
| 2 | The vendor's CRD schemas | data |
| 3 | A conformance case row | Go (test only) |
| 4 | PCI enumeration, *if* the VSP must stamp serials | Go (a table entry) |

RBAC used to be #4 on that list. There is no longer any production Go required
to add a vendor unless its cards need enumerating for serials.

## 3. A machine-readable mapping spec

`feat(mapping): add a JSON Schema for FieldMapping, with a drift guard`
(`ab5763d`)

Phase 1's third item asks for the mapping-spec format to be ratified as an OPI
subproject, *"same tier as the storage protobuf spec"*. That needs a contract
that can be versioned and depended on, rather than prose plus a Go package.

`config/mappings/fieldmapping.schema.json` is the spec in JSON Schema (draft
2020-12) form. It encodes the **rules**, not just the field names:

- `exactly one of from/cel/value` as a `oneOf`
- the reserved `Ready` condition type as a `not` pattern — so an editor rejects
  it before the controller refuses to start

Every shipped mapping and the template carry a modeline, which is what turns the
schema into completion and inline errors while a vendor writes theirs:

```yaml
# yaml-language-server: $schema=./fieldmapping.schema.json
```

A hand-written schema sitting beside the Go structs it describes is a drift
hazard — let it fall behind and a vendor's editor reports a valid field as an
error, or accepts one the engine ignores. So `schema_test.go` reflects over the
struct json tags and fails if either side has a field the other does not. That is
dependency-free, unlike validating documents, and it names the missing field in
the failure message.

## Testing

**63 Go test functions** across 10 packages, up from 54.

**14 conformance specs**, all green.

Everything new was mutation-tested — each guard broken deliberately to confirm a
test goes red:

| Mutation | Caught by |
|---|---|
| Remove the engine's status gate | 7 tests |
| Drop the gate from either shipped mapping | unit regression + conformance isolation |
| Naive `+ "s"` pluralization | `dscnodepolicys` ≠ `dscnodepolicies` |
| Skip emitted targets in RBAC generation | 9 missing-group errors |
| Non-deterministic generator output | determinism test |
| Schema declares a field Go lacks | drift guard |
| Schema drops a field Go has | drift guard |
| Schema stops reserving `Ready` | reserved-type test |

One incidental fix worth recording: adding the schema modeline shifted the
vendor template's banner by a line, which `hack/new-vendor.sh` was trimming with
a fixed `sed '1,12d'`. It now strips leading comment lines by matching, so it
cannot mis-trim on any future edit to the banner's length.

`go vet ./...` clean, `go test ./...` green, `role.yaml` unchanged.

## Where the roadmap stands

All of the architecture review's Phase 0 and Phase 1 **code** items are done:

- Phase 0 — all four, including the single-writer status model
- Phase 1.1 — the vendor scaffold
- Phase 1.2 — all four conformance dimensions gated
- Phase 1.3 — the versioned, machine-readable spec artifact now exists

**Blockers:** unchanged and external — the official AMD DSC Operator bundle. The
AMD CRDs remain authored stubs; the Go path needs no further change once real
schemas land.

**Next:** Phase 1.3's remaining half is a governance motion rather than code —
taking the mapping spec and conformance suite to the TSC as an OPI subproject, so
the contract is cross-community instead of tribal knowledge in one repo. Phase 2
of the review is an explicit watch-list (kro/Crossplane/aggregated API server)
with nothing scheduled, triggered only if a third vendor shares >70% boilerplate
with the first two.
