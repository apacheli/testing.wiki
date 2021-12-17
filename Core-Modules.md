These core modules provide most of the functionality for a Discord application to run.

## `core/cache`

TODO

## [`core/gateway`](https://github.com/apacheli/whirlybird/tree/dev/core/gateway)

This module allows your Discord application to connect to the Discord gateway and receive incoming events in real-time.

## [`core/http`](https://github.com/apacheli/whirlybird/tree/dev/core/http)

This module allows your Discord application to make HTTP requests to Discord. Whirlybird will automatically handle rate limits in an attempt to minimize 429s.

How Whirlybird stores and handles rate limits:

```ts
"{http_method_name}_{major_parameters}" -> bucket
"{bucket}_{major_parameters}" -> rate limit
```

Whirlybird will make 2 attempts at preventing `429`s: before and after a request.

## [`core/interactions`](https://github.com/apacheli/whirlybird/tree/dev/core/interactions)

This module provides tools to help verify incoming requests to your HTTP server. It also provides tools such as an application command builder and a message component builder.

## `core/oauth2`

TODO

## `core/rpc`

TODO

## [`core/types`](https://github.com/apacheli/whirlybird/tree/dev/core/types)

This module expose TypeScript types that are reflection of the [Discord Developer Documentation](https://discord.dev/). Additionally, the source can be viewed here: https://github.com/discord/discord-api-docs

## [`core/util`](https://github.com/apacheli/whirlybird/tree/dev/core/util)

This module provides utilities for the rest of the core modules to consume. You can also use them in your project as well.

## `core/voice`

TODO

#

[[&#8592; Previous Article: History of Whirlybird|History of Whirlybird]] | [[Next Article: Built-in Logging &#8594;|Built-in Logging]]
