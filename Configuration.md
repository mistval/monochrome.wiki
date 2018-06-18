The monochrome constructor takes an options argument, as shown below (the code snippet is from [the demo repo](https://github.com/mistval/monochrome-demo/blob/master/bot.js)).

```js
let bot = new monochrome({
  botToken: '', // (required) your bot's token
  botAdminIds: [''], // (optional) Discord user IDs for bot admins. They will be able to run admin-only commands like eval.
  prefixes: ['!'], // (optional) A list of default prefixes for your bot. If this is omitted, server admins won't be able to customize your bots prefixes.
  commandsDirectoryPath: commandsDirectoryPath, // (optional) The path to a directory where you will keep your command files
  messageProcessorsDirectoryPath: messageProcessorsDirectoryPath, // (optional) The path to a directory where you will keep your message processor files
  logsDirectoryPath: logsDirectoryPath, // (optional) The directory to write logs to (can be an empty string). Logs are also written to the console.
  settingsFilePath: settingsFilePath, // (optional) A path to .js file where you define the settings
  discordBotsDotOrgAPIKey: '', // (optional) If you have an API key from discordbots.org, insert it here and stats will be periodically sent.
  botsDotDiscordDotPwAPIKey: '', // (optional) If you have an API key from bots.discord.pw, insert it here and stats will be periodically sent.
  useANSIColorsInLogFiles: true,  // (optional) Whether ANSI color codes should be used in the log file or not. If you're going to be cat'ing log files in a console, you probably want this to be true. If you're going to be opening logs in notepad, you may want to set this to false.
  serverAdminRoleName: 'monochrome', // (optional) Users with a role with this name will be considered server admins able to run server admin commands.
  genericErrorMessage: 'Oh no, that command had an error! Please tell my owner to check the logs!', // (optional) If a command errors and that error escapes into core code, this message will be sent to the channel.
  genericDMReply: 'Hi <user>, say <prefix>help to see my commands!', // (optional) The bot will reply with this when DM'd, if the DM doesn't contain a command. <user> is replaced with the user's name.
  genericMentionReply: 'Hi <@user>, say <prefix>help to see my commands!', // (optional) The bot will reply like this when mentioned. <@user> mentions the user.
  missingPermissionsErrorMessage: 'I don\'t have permission to reply to that command', // (optional) If the bot cannot create a message due to missing permissions, and that error escapes into core code (which it generally should, more on that under Best Practices) then this message will be sent to the channel.
  inviteLinkDmReply: 'You can invite me to your server with this link! http://xxxxxxxx.com', // (optional) If a user DMs the bot an invite link to a server, the bot will respond with this. (Sometimes users DM bots server invite links to try to get them to join a server)
  statusRotation: [ // (optional) An array of statuses to rotate through.
    '@ me for help!',
    'eating chicken',
    'buying games on steam'
  ],
  statusRotationIntervalInSeconds: 600, // (optional) How often to change status.
  erisOptions: undefined, // (optional) Arguments to pass to the Eris Client constructor. See https://abal.moe/Eris/docs/Client
});
```

### Bot token (required)

This is your bot token from [your Discord applications](https://discordapp.com/developers/applications/me). It is the only required argument.

### botAdminIds (optional)

This is an array of Discord user IDs for bot admins. Bot admins can run bot administrator commands such as **eval**, **shutdown**, and any other commands that you specify as bot administrator commands.

### prefixes (optional)

This is an array of strings that represents the default prefixes for your bot. When you write commands, you will specify aliases for those commands. If your bot's prefix is **!** and your help command's alias is **help**, then users can invoke the help command by saying **!help**. Server admins can customize the bot's prefixes in their server.

This argument is optional. If it is omitted, it is the equivalent of having one prefix that is an empty string, and server admins will not be able to change it. For example, the help command described above would only be able to be invoked by saying **help**.

### commandsDirectoryPath (optional)

This argument is a path to the directory where you keep your command files. Monochrome will attempt to load all commands in this directory.

### messageProcessorsDirectoryPath (optional)

This argument is a path to the directory where you keep your message processor files. Monochrome will attempt to load all message processors in this directory.

### logsDirectoryPath (optional)

This argument is a path to the directory where you would like monochrome to store log files. If omitted, no log files will be stored.

### settingsFilePath (optional)

This argument is a path to the file in which you define your bots settings.

### discordBotsDotOrgAPIKey (optional)

If you have an API key from [discordbots.org](https://discordbots.org/), add it here and your server count will be periodically sent.

### botsDotDiscordDotPwAPIKey (optional)

If you have an API key from [bots.discord.pw](https://bots.discord.pw/), add it here and your server count will be periodically sent.

### useANSIColorsInLogFiles (optional)

ANSI colors are by default not rendered by most text editors, so if you would prefer your log files not to have them, set this to false. It is true by default.

### serverAdminRoleName (optional)

Users with a role with this name will be considered server admins able to run server admin commands, even if they don't have any administrator privileges in the server.

### genericErrorMessage (optional)

If your code throws and does not catch an error, this message will be sent to the user.

### genericDMReply (optional)

If a user DMs the bot, and the DM is not a command and does not trigger a message processor, this message will be sent. **\<user\>** will be replaced with the user's username, and **\<@user\>** will be replaced with a mention.

### genericMentionReply (optional)

If a user mentions the bot, and the mention is the very first part of the message, this message will be sent. **\<user\>** will be replaced with the user's username, and **\<@user\>** will be replaced with a mention.

### missingPermissionsErrorMessage (optional)

If the bot cannot create a message due to missing permissions, and that error escapes into core code, the bot will attempt to send this message. The bot may not have permission to send any message whatsoever, in which case this message also cannot be sent and the bot will do nothing.

### inviteLinkDmReply (optional)

If a user DMs the bot an invite link to a server, the bot will respond with this. (Sometimes users DM bots server invite links to try to get them to join a server)

### statusRotation (optional)

An array of "now playing" statuses to rotate through.

### statusRotationIntervalInSeconds (optional)

How often (in seconds) to change status. This argument must be provided if the statusRotation argument is provided and has more than 1 status in the array.

### erisOptions (optional)

Arguments to pass to the Eris Client constructor. See [Eris documentation](https://abal.moe/Eris/docs/Client).