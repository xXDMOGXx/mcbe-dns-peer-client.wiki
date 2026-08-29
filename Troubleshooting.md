# Troubleshooting

| Symptom | Check |
|---------|--------|
| `waitReady` false, no chat | DNS pack not enabled, or discovery timeout |
| Yellow outdated line | Schema mismatch — update DNS or this client |
| `no_gateway` | Look at / pass a Gateway, not a drive or cable |
| `no_energy_port` | `energyStock` / energy subscribe at Adapter need a Power Adapter (`xxdmogxx_dns:energy_port`) |
| `unpaired` | No Interface facing this advertised cell, or source dropped; `forgetPair` |
| Offer `n` 0 / bounce-all | Power supply off, empty UPS, or you bounced the offer |
| `subscribeEnergy` `err` `bad` | Call `register({ source })` first |
| Items sit in output | `signal: true` and you never `outputsReady`; or network full — wait for wake, do not spam ready |
| Interface never pairs | Fingerprint **match** does not walk unpaired Interfaces; place the machine or change the adapter set (miss). Furnace-family ids are ignored |
| Whole input stack vanished | Copy stacks with `new ItemStack`; do not mutate a live slot while awaiting |
| `unknown_slot_protocol` / `unknown_energy_protocol` | Only `"dorios"` / `"ipc"` (energy) as documented |
