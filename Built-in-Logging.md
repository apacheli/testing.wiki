Whirlybird automatically logs events to the console by default. If you wish to use the logger, you can import it from [`core/util`](https://github.com/apacheli/whirlybird/tree/dev/core/util).

In your `deps.ts` file:

```ts
export { logger } from "https://github.com/apacheli/whirlybird/raw/dev/core/util/mod.ts";
```

Logger levels:

- `debug` - A general overview describing the steps of an operation.
- `error` - An error has occurred, but the current process can still operate.
- `fatal` - A fatal error has occurred, and the current process should probably terminate.
- `info` - Useful for confirming if an operation was executed successfully.
- `trace` - Provides context for an operation on the smallest level.
- `warn` - Something unintentional may have happened. It may need to resolve, but you can usually ignore it.

Whirlybird also provides logger colors. Some operating systems or source-code editors may not support every color.

```ts
import { logger } from "https://github.com/apacheli/whirlybird/raw/dev/core/util/mod.ts";

logger.info(`Woah, this ${logger.yellow("message")} is yellow!`);
```

#

[[&#8592; Previous Article: Core Modules|Core Modules]] | [[Next Article: Generated Documentation Reference &#8594;|Generated Documentation Reference]]
