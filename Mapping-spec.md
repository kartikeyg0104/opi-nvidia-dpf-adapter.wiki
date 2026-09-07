# Deep dive — why the OPI→DPF mapping is data, not code

The obvious way to write this adapter is a controller with a `switch obj.GetKind()` and a
hardcoded struct copy per OPI kind. That was rejected early.

Instead the controller loads `config/mappings/*.yaml` at runtime and interprets them. Each
`FieldMapping` doc declares what to watch, what to emit, and how fields move — using
JSONPath for field selection and CEL for anything conditional or computed.

```
OPI DataProcessingUnit   --mapping yaml-->  DPUDevice + DPUFlavor + BFB + DPU
OPI ServiceFunctionChain --mapping yaml-->  DPUService (one per Helm chart NF)
```

**Why it matters**

- A new OPI field, or a DPF schema bump, is a YAML edit and a test — not a controller change.
- The interpreter is testable with no cluster: `go test ./pkg/mapping/ -count=1`.
- Status mirroring (Week 4) reuses the same schema, so the reverse direction is data too.

**What is deliberately *not* in the mapping**

Hardware identity. `serialNumber` is never invented by the translator — the NVIDIA VSP
(`cmd/vsp`) enumerates hardware and stamps
`provisioning.dpu.nvidia.com/serial-number` as an annotation, and the mapping reads it
from there.

Full schema reference: `docs/mapping-spec.md` in the adapter repo.
