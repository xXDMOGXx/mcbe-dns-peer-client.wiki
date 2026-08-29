# API

```ts
import { createBedrockClient } from "@mcbe-dns-peer/client/bedrock";

const dns = createBedrockClient({
  onEnergyOffer(items) {
    return []; // empty = took all
  },
  onEnergyCollect(items) {
    return items; // send allocated
  },
});
```

Ship `dns-peer-client.js` from [mcbe-dns-peer-client Releases](https://github.com/xXDMOGXx/mcbe-dns-peer-client/releases). Do not depend on a Minecraft addon monorepo.

| Method | Role |
|--------|------|
| `waitReady()` | Handshake; `false` if missing/mismatch |
| `stock` / `list` / `deposit` / `withdraw` | Gateway items (uniques via `ItemStack` / snap) |
| `craftStart` | Gateway autocraft Confirm |
| `addAdapter` / `clearAdapters` / `register({ source })` | Advertise machines (`source` required for ipc energy) |
| `registerAdapter` | Single raw map (prefer `addAdapter` + `register`) |
| `outputsReady(at)` | Job finished at machine cell |
| `subscribeEnergy` / `unsubscribeEnergy` | Take watts (machine ipc or Adapter) |
| `subscribeEnergyDeposit` / `unsubscribeEnergyDeposit` | Push watts at Adapter |
| `energyStock` | Query Adapter watts |
| `rememberPair` / `forgetPair` / `isPaired` | Latch (Bedrock client auto-loads) |
| `onWake` / `onPair` / `onUnpair` | Subscribe; returns unsubscribe |
| `dispose()` | Drop IPC listeners |

One-shot energy: subscribe, handle the next offer/collect for that locator, unsubscribe.

`Locator`: `{ d, x, y, z }` (`d` = dimension id). Tags: `xxdmogxx_dns:gateway`, `xxdmogxx_dns:energy_port`.

Reply: `{ ok, err?, n?, u?, snap? }`. List adds `items[]` `{ snap, n }`.
