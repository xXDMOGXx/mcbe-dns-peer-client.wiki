# Performance (required hooks)

DNS is cheap if you only talk when a machine is paired and a job needs work. Spam is your interval.

## Pair gate

- Track pair with `onPair` / `onUnpair` / `isPaired`. `createBedrockClient` already loads latches once — do **not** call `getDynamicPropertyIds` on the request path.
- Do not `outputsReady` or run a per-tick job loop on unpaired cells.
- `forgetPair` on **your** machine break and on `unpaired` replies.

## Jobs and I/O

- Prefer `signal: true`. Start or inspect the job on `onWake` (and on `onPair` / after a successful finish if you chain). Do **not** poll every advertised machine every tick to see if a job can start.
- `outputsReady` **once** at job complete. No peer-side retry; DNS retries drain when storage/power unblocks and `wake`s you if items actually moved.
- Poll adapters (`signal` omitted) are a 1s lane on DNS. Use them only when you cannot signal.

## Energy (`"ipc"`)

- `subscribeEnergy(at, wantPerTick)` while paired and the buffer is not full (even with no job). `wantPerTick` is usually remaining room.
- `subscribeEnergyDeposit(adapter, canPushPerTick)` while you have surplus to push into DNS.
- One offer invoke and one collect invoke per addon per tick that has lines — you do not invoke per machine per tick.
- Bounce watts you cannot store. Send less than allocated on collect if you cannot give that much.
- Unsubscribe when full / empty / unpair / your block break.
- One-shot: subscribe, handle that locator on the next offer/collect, unsubscribe.
- `"dorios"`: do not subscribe; DNS writes the tank.

## Register

- `addAdapter` every map, then **one** `register({ source })` per session (within 1200 ticks). Fingerprint match skips persist rewrite and the unpaired Interface walk — do not re-send maps every tick.
- Optional `onFingerprint("match" | "miss")` for your own once-per-register log. Do not log per tick.

## Locators

- Storage/craft: Gateway only (`hasTag("xxdmogxx_dns:gateway")`). Energy stock / take / push: Power Adapter (`hasTag("xxdmogxx_dns:energy_port")`). Machine take/outputs/wake: **your** cell.
- Never persist Interface or Power Adapter positions.
