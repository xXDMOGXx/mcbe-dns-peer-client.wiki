# Pairing, wake, outputs

DNS `send`s `dnspeer.pair` / `dnspeer.unpair` at **your machine** Locator when the Interface↔cell link is created or destroyed. It does **not** replay every pair on `dnspeer.ready`. Power supply off is **not** unpair.

`createBedrockClient()` remembers that in your world DPs (load-once into RAM).

```ts
dns.onPair((at) => {
  void dns.subscribeEnergy(at, wantPerTick);
});
dns.onUnpair((at) => {
  void dns.unsubscribeEnergy(at);
});
dns.onWake((at) => { /* insert landed, or drain moved items — check whether a job can start */ });

const ready = await dns.outputsReady(machine);
// unpaired → err "unpaired", no drain
// paired → ok even if DNS cannot take items yet
```

**`outputsReady`**: invoke **once** when a job finishes (`signal: true`). Do not retry. If the network cannot deposit yet, DNS keeps `pendingOutputsReady` and retries on a later storage or power mutation (not a quiet tick).

**`wake`**: after insert, and after a drain that **moved** items.

**Your block break**: DNS cannot run your `onBreak`. Call `forgetPair(at)`, `unsubscribeEnergy(at)`, and drop local job state. Also treat `err: "unpaired"` on `outputsReady` / `subscribeEnergy` as a stale latch (you were down when we unpaired).
