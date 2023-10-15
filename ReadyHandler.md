# ReadyHandler

Ready handler is a handler that runs a set of functions when the bot starts.

## Constructor

- `client`: Discord.js Client Instance
- `...functions`: Functions to run when the `execute()` method is called, and the ready event has been emitted. Functions may take one parameter (client) or none.

```js
const { ReadyHandler } = require("int4d")

const ready = new ReadyHandler(client,
    (client) => {
        console.log(`${client.user.tag} is ready!`);
    },
    () => {
        console.log("Lol another function")
    }
)
```

## Methods

### `execute()`

Start listening for the bot's ready event and execute functions once the event is called.

```js
const ready = new ReadyHandler(client, ...)

ready.execute()
```


---
ReadyHandler is defined [here](https://github.com/YetNT/int4d/src/handler/ready.ts)