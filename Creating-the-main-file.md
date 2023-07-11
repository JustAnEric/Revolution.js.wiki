Make a file. We recommend calling it index.js.

## Code for ES6 (recommended)
To use ES6, put `"type": "module"` into your package.json.
```js
// Importing a module
import { Bot } from 'revolution.js';

const client = new Bot({
  token: process.env.token,
  name: 'Bot',
  channels: ["revolution~chat"]
});

await client.run()
  
client.listen("ready", () => {
  console.log("Hello. The bot is online!")
});
```

## Code for CommonJS
```js
(async () => {
  const { Bot } = await import("revolution.js")

  const client = new Bot({
    token: process.env.token,
    name: 'Bot',
    channels: ["revolution~chat"]
  });

  await client.run()
  
  client.listen("ready", () => {
    console.log("Hello. The bot is online!")
  });
})()
```

## Running the code
To run the code we just made, type `node index.js` into the console. If you see "Hello. The bot is online!", it means that you're good to go.