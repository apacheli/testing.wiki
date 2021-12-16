To know if someone has joined your server, you need to connect to the gateway. Additionally, you will also need to enable the "server members intent" for you application. Visit [Discord Developer Portal](https://discord.com/developers/applications) to find your application, and then click "Bot."

![](https://user-images.githubusercontent.com/43933794/146430539-3c0f7ed5-06ee-49ff-8379-ba821b549cc3.png)

To connect to the gateway, you can use [`core/gateway`](https://github.com/apacheli/whirlybird/tree/dev/core/gateway). In your `deps.ts` file:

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

To send a message, you can use [`core/http`](https://github.com/apacheli/whirlybird/tree/dev/core/http). In your `deps.ts` file:

```ts
export * from "https://raw.githubusercontent.com/apacheli/whirlybird/dev/core/http/mod.ts";
```

Next, specify the ID of the channel. Replace `<CHANNEL_ID>` with your desired channel's ID.

```ts
const channelId = "<CHANNEL_ID>";
```

In each of the cases:

```ts
    case GatewayEvents.GuildMemberAdd: {
      const member = payload.d;

      await http.createMessage(channelId, {
        content: `Welcome, ${member.user.username}.`,
      });
      break;
    }

    case GatewayEvents.GuildMembeRemove: {
      const member = payload.d;

      await http.createMessage(channelId, {
        content: `Goodbye, ${member.user.username}.`,
      });
      break;
    }
```

When connecting to the gateway, you must include the `GUILD_MEMBERS` intent.

```ts
const gateway = new GatewayClient(token, {
  handleEvent: (payload) => {
    console.log(`Got an event: ${payload.t}`);
  },
  intents: GatewayIntents.GuildMessages | GatewayIntents.GuildMembers,
  url: "wss://gateway.discord.gg?v=9",
});
```

#

[[&#8592; Previous Article: Programming a Ban Command|Programming a Ban Command]] | [[Next Article: Using Environment Variables &#8594;|Using Environment Variables]]
