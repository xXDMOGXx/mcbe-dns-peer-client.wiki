# DNS peer client (schema 1)

`@mcbe-dns-peer/client` lets another Minecraft Bedrock behavior pack use **Digitally Networked Storage** without listing the DNS pack UUID in `packDependencies`.

Enable both packs. If DNS is missing, `waitReady()` is false and you keep your own storage. There is no auth: a Gateway or a paired Machine Interface is the only gate.

**Schema** is Int32 `1` on `dnspeer.ready` / `dnspeer.hello`. Each isolate still loads its own [`mcbe-ipc`](https://github.com/OmniacDev/MCBE-IPC).

| You want | Use |
|----------|-----|
| Items / unique stacks / autocraft | A player-placed **Gateway** on that data network |
| Your machine filled/drained by a Machine Interface | `addAdapter` + `register({ source })` |
| Watts into/out of DNS | A **Power Adapter** (`energy.stock` / `deposit` / `withdraw`) |
| Watts for **your** machine | Interface Power supply + `energyProtocol` `"dorios"` or `"ipc"` |

Start: [Installation](Installation) · [Handshake](Handshake) · [Performance](Performance)

Do not persist Interface or Power Adapter coordinates. Pairing is DNS-owned; you latch **your** machine cells only ([Pairing, wake, outputs](Pairing-and-Wake)).
