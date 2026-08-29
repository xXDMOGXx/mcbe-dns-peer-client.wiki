# Installation

## Drop-in JS (no bundler)

Download `dns-peer-client.js` from [mcbe-dns-peer-client Releases](https://github.com/xXDMOGXx/mcbe-dns-peer-client/releases). Place Omniac’s module beside it as `mcbe-ipc.js`. Import the client from your pack scripts.

You also need the **Digitally Networked Storage** host behavior pack enabled on the world. Do **not** add its UUID to `packDependencies`.

`mcbe-ipc` is from [OmniacDev/MCBE-IPC](https://github.com/OmniacDev/MCBE-IPC).

```ts
import { createBedrockClient } from "./dns-peer-client.js";

const dns = createBedrockClient({
  onEnergyOffer(items) {
    return [];
  },
  onEnergyCollect(items) {
    return items;
  },
});
```

`createBedrockClient` loads pair status from **your** pack’s world dynamic properties on load. Fingerprint is based on a hash of your added adapters. Pass `{ onFingerprint }` only if you want match/miss for your own diagnostics (optional).

## npm (when published)

```bash
npm install @mcbe-dns-peer/client mcbe-ipc
```
