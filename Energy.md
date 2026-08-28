# Energy

## Machine Interface (`energyProtocol`)

Sneak-toggle **Power supply** on the Interface. You never name the Interface in IPC.

| Value | Behavior |
|-------|----------|
| omit | Items only; no Interface energy |
| `"dorios"` | DNS writes the paired cell’s `dorios:energy_container`. You do not `requestEnergy`. Writes are 20-laned |
| `"ipc"` | You `requestEnergy(machineLocator, n)` at **your** cell. DNS pays **this energy tick** if the net can spare it (fair-split with other ipc drawers this tick). Not delayed to a dorios write lane |
| anything else | `register` fails (`unknown_energy_protocol`) |

```ts
const reply = await dns.requestEnergy(machine, 10);
// unpaired → ok false, err "unpaired", n 0
// paired, Power supply off / empty UPS / brownout → ok true, n 0 (still paired)
```

Do not ask for a whole job’s energy up front. There is **no reservation** across ticks. Prefer **one** request per energy tick with the watts you need **this tick** (for example 10, not ten 1-watt invokes). Do not overlap `await` on the same cell every tick (fire-and-forget the invoke, advance your clock from last `n`).

At most one outstanding request per pair per settle.

## Power Adapter (bulk watts)

`energyStock` / `energyDeposit` / `energyWithdraw` `at` must be a **Power Adapter** on a power network. Gateway / Interface / cables return `no_energy_port`. Whole watts. No pair latch. Native Dorios energy cables attach to that block only.

```ts
await dns.energyStock(adapter);
await dns.energyDeposit(adapter, 100);
await dns.energyWithdraw(adapter, 50);
```
