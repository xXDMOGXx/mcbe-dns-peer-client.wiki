# Registering machines

A Machine Interface pairs with **your** block when you advertise its `typeId`. DNS does not tick your recipes. You own the block JSON, screen, and job.

Call `addAdapter` for every map, then **one** `register({ source })` per session.

```ts
dns.addAdapter({
  ids: ["example:crusher"],
  in: [0],
  out: [2],
  signal: true, // you invoke outputsReady at job end
});
dns.addAdapter({
  ids: ["example:dorios_mill"],
  in: [],
  out: [],
  slotProtocol: "dorios",
  energyProtocol: "dorios",
});
await dns.register({ source: "example-pack" });
```

| Field | Meaning |
|-------|---------|
| `ids` | Block typeIds that may pair |
| `in` / `out` | Static collection indexes (ignored when `slotProtocol` is `"dorios"`) |
| `inv` | Default `entity` (helper at the cell). `"block"` = block inventory |
| `signal` | `true`: drain only when you `outputsReady`. Omit/`false`: 1s laned poll of outputs |
| `slotProtocol` | See [Slot protocols](Slot-Protocols) |
| `energyProtocol` | See [Energy](Energy) |

**`source`**: persist this pack’s adapter set. Call `register()` every session within 1200 ticks of `dnspeer.ready` or DNS drops the row. Matching fingerprint marks you heard and **skips** rewriting persist and walking unpaired Interfaces. Miss / new source: full list, then unpaired walk.

Omit `source` for session-only (always sends the full list).

One `source` = one set. A later `register` **replaces** the previous set for that source.

Furnace-family ids in an adapter are ignored. An in-tree DNS engine machine at a cell still wins pairing.

Do not mix raw `registerAdapter` invokes with `addAdapter` + `register` for the same source.
