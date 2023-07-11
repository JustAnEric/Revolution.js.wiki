To use commands, you'll first need to make changes to your `new Bot()` call.

```js
const client = new Bot({
  token: process.env.token,
  name: 'Bot',
  channels: ["revolution~chat"],
  commands: true, // to enable commands
  prefix: "!", // the prefix you want,
  help: true // if you want a help command
});
```

The commands parameter is used to enable commands. You can set the prefix to anything, but it's recommended to use a single character like "!" or "?". If you want us to automatically generate a help command, set the help parameter to true.

A simple command looks like this:
```js
bot.commands.command("ping", [], {"description": "Checks if the bot is up."}, (message) => {
  message.reply("Pong!")
})
```
"ping" is the name of the command. It has no arguments so we put []. The description is optional, but it's useful.