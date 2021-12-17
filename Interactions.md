You can receive interactions either from the Discord gateway or an HTTP server.

If you're using the Discord gateway, you will receive an event named `INTERACTION_CREATE`. In your `handleEvent` function, you can make a case for `INTERACTION_CREATE` events.

```ts
const handleEvent: HandleEvent = (payload) => {
  switch (payload.t) {
    case GatewayEvents.InteractionCreate: {
      // ...
      break;
    }

    case GatewayEvents.MessageCreate: {
      // ...
      break;
    }
  }
};
```

You can use [`core/http`](https://github.com/apacheli/whirlybird/tree/dev/core/http) to respond to an interaction:

```ts
    case GatewayEvents.InteractionCreate: {
      const interaction = payload.d;

      if (interaction.data?.name === "ping") {
        await http.createInteractionResponse(interaction.id, interaction.token, {
          data: {
            content: "pong",
          },
          type: InteractionCallbackType.ChannelMessageWithSource,
        });
      }
      break;
    }
```

If you are running an HTTP server, you need your application's public key. To get your application's public key, you can visit the [Discord Developer Portal](https://discord.com/developers/applications).

![](https://user-images.githubusercontent.com/43933794/146349310-466ede86-8f3e-4844-8993-238a94635fdc.png)

You can import [`core/interactions`](https://github.com/apacheli/whirlybird/tree/dev/core/interactions) into your program:

```ts
export * from "https://github.com/apacheli/whirlybird/raw/dev/core/interactions/mod.ts";
```

It will provide a function named `handleRequestEvent`. This will automatically verify requests for you.

```ts
import {
  type Handler,
  handleRequestEvent,
  InteractionCallbackType,
} from "./deps.ts";

const publicKey = Deno.env.get("PUBLIC_KEY")!;

const handler: Handler = (callback, interaction) => {
  if (interaction.data?.name === "ping") {
    callback(InteractionCallbackType.ChannelMessageWithSource, {
      content: "pong",
    });
  }
};

for await (const conn of Deno.listen({ port: 1337 })) {
  (async () => {
    for await (const event of Deno.serveHttp(conn)) {
      handleRequestEvent(publicKey, event, handler);
    }
  })();
}
```

It is mandatory to respond to an interaction. Otherwise, it will "fail." For unwanted interactions, you can reply with an ephemeral message notifying the user:

```ts
import { InteractionCallbackDataFlags } from "https://github.com/apacheli/whirlybird/raw/dev/core/types/mod.ts";

callback(InteractionCallbackType.ChannelMessageWithSource, {
  content: "Do not do that!",
  flags: InteractionCallbackDataFlags.Ephemeral,
});
```

You must enable the `application.commands` scope for you bot if you want to use your bot's application commands.

![](https://user-images.githubusercontent.com/43933794/146353416-ef584a89-9fa7-4229-b4cc-ef05edbd5219.png)

#

[[&#8592; Previous Article: Using Environment Variables|Using Environment Variables]] | [[Next Article: Sharding &#8594;|Sharding]]
