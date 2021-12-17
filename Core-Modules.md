These core modules provide most of the functionality for a Discord application to run.

## `core/cache`

## [`core/gateway`](https://github.com/apacheli/whirlybird/tree/dev/core/gateway)

This module allows your Discord application to connect to the Discord gateway and receive incoming events in real-time.

## [`core/http`](https://github.com/apacheli/whirlybird/tree/dev/core/http)

This module allows your Discord application to make HTTP requests to Discord. Whirlybird will automatically handle rate limits in an attempt to minimize 429s.

How Whirlybird stores and handles rate limits:

```ts
"{http_method_name}_{...major_parameters}" -> bucket
"{bucket}.{...major_parameters}" -> rate limit
```

Whirlybird will make 2 attempts at preventing `429`s: before and after a request.

## [`core/interactions`](https://github.com/apacheli/whirlybird/tree/dev/core/interactions)

## `core/oauth2`

## `core/rpc`

## [`core/types`](https://github.com/apacheli/whirlybird/tree/dev/core/types)

## [`core/util`](https://github.com/apacheli/whirlybird/tree/dev/core/util)

## `core/voice`

#

[[&#8592; Previous Article: History of Whirlybird|History of Whirlybird]] | [[Next Article: Built-in Logging &#8594;|Built-in Logging]]
