Handler to handle interactions, right now currently supports:

> -   buttons
> -   select menus
> -   context menus
> -   (soon) modals

## Pre-Read

Make sure wherever your store your interaction objects they follow the export the [interactions object](#interaction-object) with the minimum requirements being. **NOTE : This is the case for any interaction EXCEPT FOR [CONTEXT MENUS](#context-menu)**

```js
module.exports = {
    customId: "customId",
    callback: (i) => {
        i.update("wow!");
    },
};
```

## Constructor

-   `client`: Discord.js client
-   `path`: Path to where interactions are stored. (They can be stored in your commands folder to, as long as they meet with [interactions object](#interaction-object))
-   `loaderOptions`**(optional)**: Context Menu [Loader Options](#loaderoptions)
-   `logErrors`**(optional)**: Log errors that occur when interactons take place.

```js
const { InteractionHandler } = require("ic4d");
const path = require("path");

const interactions = new InteractionHandler(
    client,
    path.join(__dirname, "commands")
);
```

## Methods

### `start`

Start listening for all available interactions. (Context Menu, Button and Select Menu)

-   `authorOnlyMsg`**(optional)**: Message to display when a interacts with another user's interaction (onlyAuthor is set to true.)

```js
interactions.start();
```

### `buttons`

Start listening for button interactions.

-   `authorOnlyMsg`**(optional)**: Message to display when a user click's another user's button (onlyAuthor is set to true.)

```js
interactions.buttons();
```

### `selectMenus`

Start listening for select menu interactions.

-   `authorOnlyMsg`**(optional)**: Message to display when a user click's another user's select menu (onlyAuthor is set to true.)

```js
interactions.selectMenu();
```

### `contextMenus`

Start listening for context menu interactions. (After their registered)

```js
interactions.contextMenus();
```

### `registerContextMenus`

**(asynchronous function)**

Register Context Menus. Make sure your [Context Menu object](#context-menu) looks like [this](#context-menu)

-   `logAll`**(optional)**: Log context menu even if no change was performed.
-   `serverId`**(optional)**: Register all commands in a specific server. if not provided it will be application wide

```js
await interactions.registerContextMenus();
```

