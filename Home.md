# Welcome to the trsh_bot wiki!
This is where I'll document how to install and use your own version of this Twitch bot, etc.


## Getting Started:
Cloning this repo will not give you a functional Twitch bot out of the box! There are some steps which need to be taken first:
### First:
run ``npm init`` to initialize the project with `node` and `node_modules` etc.

### Second:
#### Start script:
Go to the newly created `package.json` and make sure this start script is present:
```JSON
"scripts": {
    "start": "node trshbot.js",
  }
```
#### Type:module
While in the `package.json` make sure `"type":"module"` is present at the root of the JSON object.

### Third:
Use `npm` to install the following packages:
1. `npm install tmi.js`
2. `npm install pos`
3. `npm install sqlite3`

### Fourth:
Now that trshbot has all of her dependencies, you need to go through the OAuth process with Twitch. See Documentation for that [here](https://dev.twitch.tv/docs/authentication/getting-tokens-oauth/). Here are the things you absolutely need for trshbot to work in your Twitch chat:
1. OAuth Token
2. Client ID
3. Client Secret
4. Refresh Token
#### Once you have all of the above things:
You can run trshbot using `node trshbot.js` **Expect her to crash**. The point of this initial run is to create the filesystem. She will create the following files:
##### `/data/api.json`
This is where all of your credentials should be kept and you will need to add your own values to it. It should look like this:
```JSON
{
  "OA_TOKEN": <your OAToken here>,
  "CLIENT_ID": <your client ID here>,
  "CLIENT_SECRET": <your client secret here>,
  "REDIRECT_URI": "http://localhost:3000",
  "REFRESH_TOKEN": <your refresh token here>,
  "OA_EXPIRE": "",
  "LAST_REFRESH": "",
  "Bot": {
    "PREFIX": "!",
    "CHANNEL": <your Twitch channel name here>,
    "STREAMER_NICK": "This is the name you want the bot to refer to you as in chat",
    "BOT_USERNAME": <your bot's username here>,
    "KEYWORD": <a keyword of your choice (used in messages.js)>,
    "MODLIST": [
      "moderator-username1",
      "moderator_username2",
      "moderator_username3"
    ]
  }
}
```
##### `prompts.sqlite`
This is a database specific to my Twitch chat but which I've included if you'd like to use or play around with it. It is an sqlite database which is configured to work with the `promptCommand` and the `getPrompt` command (see `commands.js`). It is a queuing system. Viewers in chat can say `!prompt <string of prompt text>` and the string will be added to the database. You as the streamer can then use `!getprompt` in chat. This will fetch the next prompt in the queue from the database and mark it as "completed" so it won't be grabbed again.

##### `quotesDB.json`
This is a JSON file which holds an object that is manipulated using the `addQuoteCommand` and `quoteCommand` (see `commands.js`).

This allows the Twitch streamer and chat to save quotes from the stream and retrieve them later. Viewers and/or the streamer can type `!addquote @<username of quote author> <quote>` and trshbot will add the quote to the JSON wherever the author is located (if they already have other quotes saved).

Then, anyone can type `!quote` to retrieve a random quote or `!quote <author name>` to get a random quote from a specific author. The retrieved quote will then be pasted in the chat by trshbot.

## Fifth (Optional):
Download and use Docker to run trshbot in a containerized environment. See [Docker Setup](trsh_bot/Docker Setup).