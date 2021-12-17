For this ping-pong example, you need to import 3 of the core modules: [`core/gateway`](https://github.com/apacheli/whirlybird/tree/dev/core/gateway), [`core/http`](https://github.com/apacheli/whirlybird/tree/dev/core/http), and [`core/types`](https://github.com/apacheli/whirlybird/tree/dev/core/types). In your `deps.ts` file:

```ts
export * from "https://github.com/apacheli/whirlybird/raw/dev/core/gateway/mod.ts";
export * from "https://github.com/apacheli/whirlybird/raw/dev/core/http/mod.ts";
export * from "https://github.com/apacheli/whirlybird/raw/dev/core/types/mod.ts";
```

In your `main.ts` file:

```ts
import {
  GatewayClient,
  GatewayEvents,
  GatewayIntents,
  type HandleEvent,
  HttpClient,
} from "./deps.ts";

const token = "Bot <TOKEN>";

const http = new HttpClient(token);

const handleEvent: HandleEvent = (payload) => {
  switch (payload.t) {
    case GatewayEvents.MessageCreate: {
      if (payload.d.content === "!ping") {
        http.createMessage(payload.d.channel_id, {
          content: "pong!",
        });
      }
      break;
    }
  }
};

const gateway = new GatewayClient(token, {
  allShardsReady: () => console.log("Hello, World!"),
  handleEvent,
  intents: GatewayIntents.GuildMessages,
  url: `wss://gateway.discord.gg?v=9`,
});

await gateway.connect();
```

An explanation for what is going on here:

Replace `<TOKEN>` with your bot's token. To get your bot's token, you can visit the [Discord Developer Portal](https://discord.com/developers/applications). Although it is unrecommended to hard-code your bot's token into your program, we will do it here for demonstration purposes.

```ts
const token = "Bot <TOKEN>";
```

![](https://user-images.githubusercontent.com/43933794/146322094-ec88670a-cef2-4065-af8f-815c2cf8d640.png)

This function will run whenever a shard receives an incoming event from the Discord gateway. Whenever a message gets sent that says `!ping`, your bot will reply with `pong!`.

```ts
const handleEvent: HandleEvent = (payload) => {
  switch (payload.t) {
    case GatewayEvents.MessageCreate: {
      if (payload.d.content === "!ping") {
        http.createMessage(payload.d.channel_id, {
          content: "pong!",
        });
      }
      break;
    }
  }
};
```

This part of the code creates our access to the Discord gateway. Whenever all shards are ready, "Hello, World!" will be logged into your console. For something as minimal as this, the only intent you will need to enable is guild messages.

```ts
const gateway = new GatewayClient(token, {
  allShardsReady: () => console.log("Hello, World!"),
  handleEvent,
  intents: GatewayIntents.GuildMessages,
  url: `wss://gateway.discord.gg?v=9`,
});
```

![](https://user-images.githubusercontent.com/43933794/146319245-628c9811-6319-438c-8c54-ceb14d3d1d6c.png)

#

[[&#8592; Previous Article: Installing Whirlybird|Installing Whirlybird]] | [[Next Article: Setting Up a Development Environment &#8594;|Setting Up a Development Environment]]
