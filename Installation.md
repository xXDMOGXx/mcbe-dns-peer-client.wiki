# Installation

## npm (when published)

```bash
npm install @mcbe-dns-peer/client mcbe-ipc
```

Until the first npm version exists, depend on the [satellite repo](https://github.com/xXDMOGXx/mcbe-dns-peer-client) or the in-monorepo package.

You also need the **Digitally Networked Storage** host behavior pack enabled on the world. Do **not** add its UUID to `packDependencies`.

`mcbe-ipc` is from [OmniacDev/MCBE-IPC](https://github.com/OmniacDev/MCBE-IPC).

## Drop-in JS (no bundler)

`pnpm --filter @mcbe-dns-peer/client build:release` (or a satellite GitHub Release) writes `dns-peer-client.js`. Place Omniac’s module beside it as `mcbe-ipc.js`. Import the client from your pack scripts.

```ts
import { createBedrockClient } from "@mcbe-dns-peer/client/bedrock";
// or: import { createBedrockClient } from "./dns-peer-client.js";

const dns = createBedrockClient();
```

`createBedrockClient` loads pair booleans from **your** pack’s world dynamic properties once. Pass `{ onFingerprint }` only if you want match/miss for your own diagnostics (optional).
