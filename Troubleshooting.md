# Troubleshooting

| Symptom | Check |
|---------|--------|
| `waitReady` false, no chat | DNS pack not enabled, or discovery timeout |
| Yellow outdated line | Schema mismatch — update DNS or this client |
| `no_gateway` | Look at / pass a Gateway, not a drive or cable |
| `no_energy_port` | Battery ops need a Power Adapter |
| `unpaired` | No Interface facing this advertised cell, or source dropped; `forgetPair` |
| `n` 0 but `ok` on `requestEnergy` | Paired; Power supply off, empty UPS, or this-tick split left you 0 |
| Items sit in output | `signal: true` and you never `outputsReady`; or network full — wait for wake, do not spam ready |
| Interface never pairs | Fingerprint **match** does not walk unpaired Interfaces; place the machine or change the adapter set (miss). Furnace-family ids are ignored |
| Whole input stack vanished | Overlapping `await requestEnergy` on a 1-tick interval — fire-and-forget, copy stacks with `new ItemStack` |
| `unknown_slot_protocol` / `unknown_energy_protocol` | Only `"dorios"` / `"ipc"` (energy) as documented |

In-tree live harness (not a product pack): `mods/dns-peer-probe` in the DNS monorepo.
