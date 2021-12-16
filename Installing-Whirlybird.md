Installing Whirlybird into your program is as simple as importing the core modules directly into your code. To clarify the README, Whirlybird is not a module itself but a collection of modules. There is no central import location. Instead, you must import each of the modules individually. You can import what you need without needing to worry about bloat.

[See the Deno manual](https://deno.land/manual/examples/manage_dependencies) to learn how to manage dependencies.

[`core/gateway`](https://github.com/apacheli/whirlybird/tree/dev/core/gateway) and [`core/http`](https://github.com/apacheli/whirlybird/tree/dev/core/http) are generally recommended for most end-users. These two modules expose the main functionality of most bots.

In your `deps.ts` file:

```ts
export * from "https://github.com/apacheli/whirlybird/raw/dev/core/gateway/mod.ts";
export * from "https://github.com/apacheli/whirlybird/raw/dev/core/http/mod.ts";
```

In your `main.ts` file:

```ts
import { GatewayClient, HttpClient } from "./deps.ts";
```

Whirlybird also provides 3 additional modules that you can import if you need them:

```ts
export * from "https://github.com/apacheli/whirlybird/raw/dev/core/interactions/mod.ts";
export * from "https://github.com/apacheli/whirlybird/raw/dev/core/types/mod.ts";
export * from "https://github.com/apacheli/whirlybird/raw/dev/core/util/mod.ts";
```

#

[[&#8592; Previous Article: Installing Deno|Installing Deno]] | [[Next Article: Ping-Pong! &#8594;|Ping-Pong!]]
