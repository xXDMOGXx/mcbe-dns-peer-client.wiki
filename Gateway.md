# Gateway storage

`stock`, `list`, `deposit`, `withdraw` use `at` = a **Gateway** block on a live data network. Drive, cable, or Interface locators return `err: "no_gateway"`. DNS resolves the cell in its graph (it does not `getBlock` on the op).

At most **64** items per deposit/withdraw.

```ts
const at = { d: "minecraft:overworld", x: 8, y: 64, z: -2 }; // Gateway
const stock = await dns.stock(at, "minecraft:dirt"); // n = simple, u = unique total
await dns.list(at, "minecraft:diamond_sword"); // items[] with snap
await dns.deposit(at, dirtStack);
const simple = await dns.withdraw(at, "minecraft:dirt", 8);
const unique = await dns.withdraw(at, "minecraft:diamond_sword", 1, listSnap);
```

`withdraw` without a snapshot takes simple stacks first (one `ItemStack`). If simple is empty, it takes the first unique identity of that `typeId`. `withdraw` with a `list` snap takes only that unique.

The public client captures/restores `ItemStack` NBT. You do not implement snapshot IO.
