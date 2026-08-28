# Pairing, wake, outputs

DNS `send`s `dnspeer.pair` / `dnspeer.unpair` at **your machine** Locator when the Interface↔cell link is created or destroyed. It does **not** replay every pair on `dnspeer.ready`. Power supply off is **not** unpair.

`createBedrockClient()` remembers that in your world DPs (load-once into RAM).

```ts
dns.onPair((at) => { /* job may start; isPaired(at) is true */ });
dns.onUnpair((at) => { /* stop requests; forgetPair is already applied by the client */ });
dns.onWake((at) => { /* insert landed, or drain moved items — check whether a job can start */ });

if (dns.isPaired(machine)) {
  await dns.requestEnergy(machine, 10);
}

const ready = await dns.outputsReady(machine);
// unpaired → err "unpaired", no drain
// paired → ok even if DNS cannot take items yet
```

**`outputsReady`**: invoke **once** when a job finishes (`signal: true`). Do not retry. If the network cannot deposit yet, DNS keeps `pendingOutputsReady` and retries on a later storage or power mutation (not a quiet tick).

**`wake`**: after insert, and after a drain that **moved** items.

**Your block break**: DNS cannot run your `onBreak`. Call `forgetPair(at)` and drop local job state. Also treat `err: "unpaired"` on `outputsReady` / `requestEnergy` as a stale latch (you were down when we unpaired).
