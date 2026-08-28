# API

```ts
import { createBedrockClient } from "@mcbe-dns-peer/client/bedrock";

const dns = createBedrockClient();
```

| Method | Role |
|--------|------|
| `waitReady()` | Handshake; `false` if missing/mismatch |
| `stock` / `list` / `deposit` / `withdraw` | Gateway items (uniques via `ItemStack` / snap) |
| `craftStart` | Gateway autocraft Confirm |
| `addAdapter` / `clearAdapters` / `register({ source })` | Advertise machines |
| `registerAdapter` | Single raw map (prefer `addAdapter` + `register`) |
| `outputsReady(at)` | Job finished at machine cell |
| `requestEnergy(at, n)` | `"ipc"` demand at machine cell |
| `energyStock` / `energyDeposit` / `energyWithdraw` | Power Adapter watts |
| `rememberPair` / `forgetPair` / `isPaired` | Latch (Bedrock client auto-loads) |
| `onWake` / `onPair` / `onUnpair` | Subscribe; returns unsubscribe |
| `dispose()` | Drop IPC listeners |

`Locator`: `{ d, x, y, z }` (`d` = dimension id).

Reply: `{ ok, err?, n?, u?, snap? }`. List adds `items[]` `{ snap, n }`.
