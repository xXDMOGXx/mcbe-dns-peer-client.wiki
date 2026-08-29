# DNS peer client (schema 1)

`@mcbe-dns-peer/client` lets another Minecraft Bedrock behavior pack interact with **Digitally Networked Storage** when it's installed without requiring it to be.

Enable both packs. If DNS is missing, `waitReady()` is false. There is no auth: a Gateway, Power Adapter, or a paired Machine Interface is the only gate to talk to the network.

**Schema** is Int32 `1` on `dnspeer.ready` / `dnspeer.hello`. Each isolate still loads its own [`mcbe-ipc`](https://github.com/OmniacDev/MCBE-IPC).

| You want | Use |
|----------|-----|
| Items / unique stacks / autocraft | A player-placed **Gateway** on that data network |
| Your machine filled/drained by a Machine Interface | `addAdapter` + `register({ source })` |
| Your machine powered by a Machine Interface | Interface Power supply + `energyProtocol` `"dorios"` or `"ipc"` |
| Watts directly into/out of DNS's power network | A **Power Adapter** (`energy.stock` / `deposit` / `withdraw`) |

Start: [Installation](Installation) · [Handshake](Handshake) · [Performance](Performance)

Do not persist Interface coordinates. Machine pairing is DNS-owned. You keep track of **your** machine's blocks only ([Pairing, wake, outputs](Pairing-and-Wake)).
