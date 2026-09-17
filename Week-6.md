# Week 6 — 9–15 September 2026

Phase 2 planning: multi-vendor architecture, and the decision to prove it with AMD Pensando.

## Multi-vendor strategy

Architected the Phase 2 interoperability approach. The TSC mandate for this repo is that
OPI→DPF field mapping is **data**, not hardcoded Go structs or a `switch` on Kind. Phase 0
and Phase 1 demonstrated that for one vendor, which is not the same as demonstrating it in
general — a single-vendor engine and a vendor-neutral engine look identical until a second
vendor arrives.

Chose AMD Pensando as that second vendor precisely because its object model is not a
rename of the DPF one. A vendor whose CRs merely spelled things differently would prove
nothing about the engine.

## Design decision

The requirement was set before any code was written: adding a second vendor must be a
change to the CEL/JSONPath mapping documents **only**, with no change to the Go translation
controller logic. Anything that forced a Go change would count as a failure of the premise,
not a detail to work around.

This framing is what made the following week's work a data change rather than a code
change, and it is the claim the expanded conformance suite was then built to test.

**Blockers:** none.

**Next:** implement Phase 2 against AMD Pensando.
