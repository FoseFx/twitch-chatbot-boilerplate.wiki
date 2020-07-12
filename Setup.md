# Setup (Full)

1. Enable 2FA in your twitch account's security settings, you need this in order to access Twitch Developers
2. You later need to create a new account for your bot, while you are here you can allow twitch to create multiple accounts with one email address

![screenshot][i1]

3. Go to [dev.twitch.tv][devtwitchtv] and [register an App][createtwitchapp].

![screenshot][i2]

4. Go through the wizard and make sure to include the `/setup/callback`, `/add/callback` and `/setup/callback` routes.

5. Create a new Twitch Account for your bot. (You need 2FA on this one aswell if you like to get verified)

6. Clone or download this repository
7. Install dependencies `npm install`


![screenshot][i3]


8. Generate a new secret and copy both the secret and your Client-ID
9. Create a `.env` file (`cp .env.example .env`) and enter all necessary information, alternatively you can use any other way of setting an environment variable
10. Build and start the bot `npm run build` and `npm run start`
11. Follow further instructions


![screenshot][i4]

12. Write your bot (`/main.ts`)

13. Deploy it
14. **Profit**

![screenshot][i5]

## Next Steps

- Customize the `/views`
- Add static files to `/public`
- Read the [tmi.js docs][tmijsdocs]
- Read the [API docs][api-docs]
- Read more about [commands and message limits][limits]
- Get your bot [known and verified][verifydocs]

[i1]: https://github.com/FoseFx/twitch-chatbot-boilerplate/blob/master/.github/images/1.jpg?raw=true
[i2]: https://github.com/FoseFx/twitch-chatbot-boilerplate/blob/master/.github/images/2.jpg?raw=true
[i3]: https://github.com/FoseFx/twitch-chatbot-boilerplate/blob/master/.github/images/3.jpg?raw=true
[i4]: https://github.com/FoseFx/twitch-chatbot-boilerplate/blob/master/.github/images/4.jpg?raw=true
[i5]: https://github.com/FoseFx/twitch-chatbot-boilerplate/blob/master/.github/images/5.png?raw=true
[devtwitchtv]: https://dev.twitch.tv/
[createtwitchapp]: https://dev.twitch.tv/docs/authentication/#registration
[tmijsdocs]: https://github.com/tmijs/docs/tree/gh-pages/_posts/v1.4.2
[limits]: https://dev.twitch.tv/docs/irc/guide#command--message-limits
[verifydocs]: https://dev.twitch.tv/docs/irc/guide#known-and-verified-bots
[api-docs]: https://fosefx.github.io/twitch-chatbot-boilerplate-core/docs/index.html
