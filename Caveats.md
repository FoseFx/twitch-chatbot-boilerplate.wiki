# Caveats

## New Routes

Even though `initialize()` also returns the express instance, you can not simply add new routes (e.g. simply do a `app.get('/test', () => {...})`).
Instead you need to use the `beforeRouteSetup` hook.

Example:

```TypeScript
const options = {
    beforeRouteSetup(app) {
        app.get('/test', (req, res) => { ... })
    }
};

const { client } = await initialize(options);
```

## Join and part chats

Normaly streamers can add the bot by visiting `/add` and remove it on `/remove`.
When the bot goes down and needs to be restarted, the list of channels is persisted in `.config/channels.json`.
If you need to, for whatever reason, join or part channels programmatically,
import the `joinChannel()` and `leaveChannel()` functions.

Example:

```TypeScript
import { joinChannel, leaveChannel } from 'twitch-chatbot-boilerplate';

...
await joinChannel("fosefx");
await leaveChannel("fosefx");
...
```