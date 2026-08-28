# Slot protocols

Optional `slotProtocol` on `addAdapter`. Schema stays **1**.

| Value | I/O |
|-------|-----|
| omit | Static `in[]` / `out[]` indexes |
| `"dorios"` | Live Complex item IO: insert every **set input** face, drain every **set output** face (`dorios:container` helper). Contacting face is pairing only |
| anything else | `register` fails (`unknown_slot_protocol`) |

Unset faces do nothing. Missing Complex / no helper: skip that insert or drain; stay paired. DNS does not use Basic-all-indexes or hopper-style any-face fallback.

`"dorios"` with `inv: "block"` is still entity + family; block inventory is not that protocol.
