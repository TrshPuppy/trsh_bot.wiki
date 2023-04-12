# Create the filesystem
The first time trshbot is run, she will create the required filesystem.

Use `node trshbot.js` to run trshbot. 

**NOTE:** She will crash the first time! This is because you need to add your Oauth credentials to `/data/api.json` which will not be present until after the first time you run her.

On first run trshbot will also create:
## Prompt database
The prompt database (`/data/prompt.sqlite`) is an SQL database trshbot uses to save and retrieve prompts from Twitch chat. 

The database is configured to work with the `promptCommand` and the `getPrompt` command (see `commands.js`). It is a queuing system. Viewers in chat can say `!prompt <string of prompt text>` and the string will be added to the database. It will be empty until a prompt is added by you or a viewer.

You as the streamer can then use `!getprompt` in chat. This will fetch the next prompt in the queue from the database and mark it as "completed" so it won't be grabbed again.

This was made specifically for my Twitch channel but I've included it here so you can use it too (however you like).

## Quotes "database"
This is a JSON file (`/data/quotesDB.json`) which holds an object that is manipulated using the `addQuoteCommand` and `quoteCommand` (see `commands.js`). It will be empty until the first quote is added by you or a viewer.

This allows the Twitch streamer and chat to save quotes from the stream and retrieve them later. Viewers and/or the streamer can type `!addquote @<username of quote author> <quote>` and trshbot will add the quote to the JSON wherever the author is located (if they already have other quotes saved).

Then, anyone can type `!quote` to retrieve a random quote or `!quote <author name>` to get a random quote from a specific author. The retrieved quote will then be pasted in the chat by trshbot.

NOTE: the plan is to also use sqlite for this in the future...

## API JSON
This is a JSON file (`/data/api.json`) where your OAuth credentials need to be stored. As with the quotes JSON, this file will be created by trshbot but will be empty. **It is your job to fill it with your OAuth credentials** (see [[here|OAuth]] for instructions on how to get your credentials from Twitch).

Once you have your credentials, edit this file to look like this:
```JSON
{
  "OA_TOKEN": <your OAToken here>,
  "CLIENT_ID": <your client ID here>,
  "CLIENT_SECRET": <your client secret here>,
  "REDIRECT_URI": "http://localhost:3000",
  "REFRESH_TOKEN": <your refresh token here>,
  "OA_EXPIRE": 0,
  "LAST_REFRESH": 0,
  "Bot": {
    "PREFIX": "!",
    "CHANNEL": <your Twitch channel name here>,
    "STREAMER_NICK": "This is the name you want the bot to refer to you as in chat",
    "BOT_USERNAME": <your bot's username here>,
    "KEYWORD_PLURAL": <the plural form of your keyword, to replace random words in chat messages (see message.js)>,
    "KEYWORD_SINGULAR": <the singular version of your keyword>,
    "MODLIST": [
      <your twitch username>,
      "username of a moderator on your channel",
      "moderator_username2"
    ]
  }
}
```

[[Back to Home|Home]]