# Handshake

Subscribe to `dnspeer.ready` **and** `invoke` `dnspeer.hello`. The client’s `waitReady()` does both. Do not branch on “I started late.”

```ts
const dns = createBedrockClient();
if (!(await dns.waitReady())) {
  // DNS missing, or schema mismatch — keep your own storage
}
```

| Situation | Result |
|-----------|--------|
| Host schema 1, client 1 | Ready |
| No DNS / no reply in ~100 ticks | `false`, **no** mismatch chat |
| Host older than this client, or hello schema > 1 | Once: `Digitally Networked Storage is outdated.` (content log + yellow chat) |
| Host newer than this client | Once: `This addon is using an outdated DNS client.` |

Missing peer is silent on the DNS side. DNS does not require your pack.
