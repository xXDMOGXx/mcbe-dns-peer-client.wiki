# Gateway storage

Determine if a block is a gateway with `block.hasTag("xxdmogxx_dns:gateway")`.

For `stock`, `list`, `deposit`, `withdraw` use `at` = a **Gateway** block on a live data network. Any other block coord returns `err: "no_gateway"`.

At most **64** items per deposit/withdraw. You are given the real ItemStack.

```ts
const at = { d: "minecraft:overworld", x: 8, y: 64, z: -2 }; // Gateway coordinates
const stock = await dns.stock(at, "minecraft:dirt"); // n = simple, u = unique total
// An array of items[]. Unique items return a snapshot (collection of allunqiue data like names, enchants, durability, etc)
await dns.list(at, "minecraft:diamond_sword");
await dns.deposit(at, dirtStack);
const simple = await dns.withdraw(at, "minecraft:dirt", 8);
const unique = await dns.withdraw(at, "minecraft:diamond_sword", 1, listSnap);
```

`withdraw` without a snapshot takes simple stacks first (one `ItemStack`). If simple is empty, it takes the first unique identity of that `typeId`. `withdraw` with a `list` snap takes only that unique.

The public client captures/restores `ItemStack` NBT. You do not implement snapshot IO.
