# Performance (required hooks)

DNS is cheap if you only talk when a machine is paired and a job needs work. Spam is your interval.

## Pair gate

- Track pair with `onPair` / `onUnpair` / `isPaired`. `createBedrockClient` already loads latches once — do **not** call `getDynamicPropertyIds` on the request path.
- Do not `requestEnergy`, `outputsReady`, or run a per-tick job loop on unpaired cells.
- `forgetPair` on **your** machine break and on `unpaired` replies.

## Jobs and I/O

- Prefer `signal: true`. Start or inspect the job on `onWake` (and on `onPair` / after a successful finish if you chain). Do **not** poll every advertised machine every tick to see if a job can start.
- `outputsReady` **once** at job complete. No peer-side retry; DNS retries drain when storage/power unblocks and `wake`s you if items actually moved.
- Poll adapters (`signal` omitted) are a 1s lane on DNS. Use them only when you cannot signal.

## Energy (`"ipc"`)

- One `requestEnergy` per energy tick per machine, `n` = watts needed **this tick**. Batch that tick’s demand into one invoke; do not 1 W × 10 or overlapping `await`s.
- Do not pre-pay a 3-second job. No UPS hold across ticks.
- `"dorios"`: do not IPC-request; DNS writes the tank on its write lane.

## Register

- `addAdapter` every map, then **one** `register({ source })` per session (within 1200 ticks). Fingerprint match skips persist rewrite and the unpaired Interface walk — do not re-send maps every tick.
- Optional `onFingerprint("match" | "miss")` for your own once-per-register log. Do not log per tick.

## Locators

- Storage/craft: Gateway only. Energy battery ops: Power Adapter only. Machine energy/outputs/wake: **your** cell.
- Never persist Interface or Power Adapter positions.
