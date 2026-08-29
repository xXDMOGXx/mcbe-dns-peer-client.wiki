# Energy

Public drop-in: [mcbe-dns-peer-client](https://github.com/xXDMOGXx/mcbe-dns-peer-client) (`dns-peer-client.js` from that repo’s Releases). Copy `mcbe-ipc` into your pack.

Find locators with `block.hasTag("xxdmogxx_dns:gateway")` or `block.hasTag("xxdmogxx_dns:energy_port")`. Power Adapter also has `dorios:energy` for UtilityCraft cables.

## Machine Interface (`energyProtocol`)

Sneak-toggle **Power supply** on the Interface. You never name the Interface in IPC.

| Value | Behavior |
|-------|----------|
| omit | Items only; no Interface energy |
| `"dorios"` | DNS writes the paired cell’s `dorios:energy_container`. You do not subscribe. |
| `"ipc"` | `subscribeEnergy` at **your** cell. DNS offers watts; you bounce what you cannot store. |
| anything else | `register` fails (`unknown_energy_protocol`) |

`register({ source })` is required. Pass `onEnergyOffer` / `onEnergyCollect` into `createBedrockClient`.

```ts
const dns = createBedrockClient({
  onEnergyOffer(items) {
    return []; // empty = took all; bounce `{ at, n }` you cannot store
  },
  onEnergyCollect(items) {
    return items; // send the allocated `n` (or less)
  },
});

await dns.register({ source: "myaddon" });

await dns.subscribeEnergy(machine, wantPerTick);
await dns.subscribeEnergyDeposit(adapter, canPushPerTick);

await dns.unsubscribeEnergy(machine);
await dns.unsubscribeEnergyDeposit(adapter);
```

Subscribe `ok` false / `err` `"unpaired"`: drop the latch (`forgetPair`). A bounce of the whole offer means you took nothing that tick — that is not unpair.

**One-shot:** subscribe, on the next offer or collect handle that locator, then unsubscribe. There is no `energyDeposit` / `energyWithdraw` invoke.

Unsubscribe take when the tank is full, on `onUnpair`, and on **your** block break. Unsubscribe deposit when you have no surplus.

## Power Adapter

`energyStock` `at` must be a Power Adapter on a power network (`hasTag("xxdmogxx_dns:energy_port")`). Gateway / Interface / cables return `no_energy_port`. Whole watts. No pair latch.

Take: `subscribeEnergy(adapter, wantPerTick)`. Push: `subscribeEnergyDeposit(adapter, canPushPerTick)`.

```ts
await dns.energyStock(adapter);
await dns.subscribeEnergy(adapter, 50);
await dns.subscribeEnergyDeposit(adapter, 40);
```
