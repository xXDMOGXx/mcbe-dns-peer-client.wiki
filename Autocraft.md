# Autocraft

`craftStart(at, typeId, n)` queues the same Confirm amount a player would start from a Dispatcher, at a **Gateway** on that data network.

```ts
const reply = await dns.craftStart(gateway, "minecraft:stick", 8);
```

| Reply | Meaning |
|-------|---------|
| `ok`, `n` | Queued that many |
| `err: "no_gateway"` | `at` is not a Gateway on a live data network |
| `err: "no_pattern"` | No matching pattern in that network’s Pattern Database |

This does not pick Core clock or node width; DNS already does that the same way as in-game Confirm.
