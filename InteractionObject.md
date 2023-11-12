Package also requires that wherever you store your interaction object (buttons, select menus, context menus etc), they have thesse minimum requirements:

## Normal (button)

```js
module.exports = {
    customId: "button1",
    type: "button",
    callback: (i) => {
        // callback
    },
};
```

## Author Only (selectMenu)

Not required but is handy

```js
module.exports = {
    customId: "selectMenu",
    type: "selectMenu",
    authorOnly: true,
    callback: (i) => {
        // callback
    },
};
```

## Takes in client

Not required, but also handy

```js
module.exports = {
    customId: "button1",
    callback: (i, client) => {
        // callback
    },
};
```

## Context Menu

This works a little differently to ones above, that's why it has it's own category lol.

```js
const { ApplicationCommandType } = require("discord.js");

module.exports = {
    name: "modla",
    isCommand: false,
    type: ApplicationCommandType.User,
    callback: (interaction) => {
        const user = interaction.targetUser;
    },
};
```

or

```js
const {
    ContextMenuCommandBuilder,
    ApplicationCommandType,
} = require("discord.js");

module.exports = {
    ...new ContextMenuCommandBuilder()
        .setName("Balls")
        .setType(ApplicationCommandType.Message),
    isCommand: false,
    callback: (interaction) => {
        const message = interaction.targetMessage;
    },
};
```

