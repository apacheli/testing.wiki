To know if someone has joined your server, you need to connect to the gateway. Additionally, you will also need to enable the "server members intent" for you application. Visit [Discord Developer Portal](https://discord.com/developers/applications) to find your application, and then click "Bot."

![](https://user-images.githubusercontent.com/43933794/146430539-3c0f7ed5-06ee-49ff-8379-ba821b549cc3.png)

To connect to the gateway, you can use [`core/gateway`](https://github.com/apacheli/whirlybird/tree/dev/core/gateway).

In your `deps.ts` file:

```ts
export * from "https://github.com/apacheli/whirlybird/raw/dev/core/gateway/mod.ts";
```

You will receive two events: `GUILD_MEMBER_ADD` and `GUILD_MEMBER_REMOVE`. In your `handleEvent` function, create a case for both of these events:

```ts
const handleEvent: HandleEvent = (payload) => {
  switch (payload.t) {
    case GatewayEvents.GuildMemberAdd: {
      // ...
      break;
    }

    case GatewayEvents.GuildMembeRemove: {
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

#

[[&#8592; Previous Article: Programming a Ban Command|Programming a Ban Command]] | [[Next Article: Using Environment Variables &#8594;|Using Environment Variables]]
