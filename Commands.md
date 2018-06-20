This article describes how to write commands.

### Example commands

The monochrome demo comes with a bunch of [example commands](https://github.com/mistval/monochrome-demo/tree/master/commands). Some of these are very useful and are ready to be used in production. They are provided as example commands instead of being included in the NPM package so that you can easily view and edit them to your taste.

Example commands that are likely to be useful are:

* about.js
* broadcast.js
* eval.js
* help.js
* reload.js
* servers.js
* setavatar.js
* settings.js
* shutdown.js

Most of these will work without additional configuration. The help.js command requires a list of commands in the order you want them to appear in the help. That list is near the top of the file. The about command can be completed by adding the information you want users to know about your bot.

The other example commands are merely for demonstration purposes and are likely not useful to you otherwise. You can remove them simply by deleting the command file.

### Writing a new command

A command file should look like this, and should be added to the commands directory that you specify when you [configure monochrome](https://github.com/mistval/monochrome/wiki/Configuration). Read the comments to learn about what each option does.

```js
module.exports = {
  commandAliases: ['hello', 'hi'], // (required) Aliases for the command
  uniqueId: 'hello', // (required) Can be anything, as long as it's unique, and you shouldn't change it.
  commandAliasesForHelp: ['hello'], // (optional) The aliases that will appear in the auto-generated help. This is useful if you want the bot to respond to a certain alias, but you want to deprecate that alias or you would prefer for users to use other aliases. If your command provides this array, then only the aliases in this array will appear in the help.
  shortDescription: "You say <prefix>hello, I say Hello World!", // (optional) A one, maybe two sentence description that will appear in the help. <prefix> will be replaced with the server's primary prefix.
  longDescription: "You say <prefix>hello, I say Hello World! It's my most amazing feature", // (optional) A longer description that will appear in the advanced help for the command. If not provided, shortDescription will be used as the longDescription. <prefix> will be replaced with the server's primary prefix.
  usageExample: "<prefix>hello", // (optional) An example of how the user should invoke the command. If the command doesn't take any arguments (like this one), then there is probably no need to provide this. <prefix> will be replaced with the server's primary prefix.
  requiredSettings: ['hello/hello_text'], // (optional) What settings this command requires. See the Settings section of the documentation for more details.
  serverAdminOnly: false, // (optional) If true, only server admins can use this command. False by default.
  botAdminOnly: false, // (optional) If true, only bot admins can use this command. False by default.
  canBeChannelRestricted: true, // (optional) If true, then server admins can control which channels this command is allowed to execute in. If false, they cannot. True by default.
  attachIsServerAdmin: false, // (optional) If true, the msg object will have an authorIsServerAdmin property you can use to determine if the user is a server admin. False by default due to small but non-negligible performance cost.
  action(bot, msg, suffix, monochrome, settings, extension) { // Your code here! The bot argument is Eris.Client and the msg argument is Eris.Message. See the Eris help for info about them: https://abal.moe/Eris/docs. The suffix is the arguments for the command (for example if the user says "bot!hello 123" then the suffix is "123"). The monochrome argument is the monochrome instance that you instantiated to run your bot. The settings argument is an object containing the required settings for the command. See the monochrome/commands/countdown.js command for an example. The extension argument is discussed below.
    return bot.createMessage(msg.channel.id, 'Hello World!');
  },
  canHandleExtension(extension) { // Return whether the command can handle a given extension (see below)
    return false;
  }
};
```

### What to return from a command

A command is not required to return anything. But if possible, you should return a promise that represents the final fulfillment status of the command. If you return a promise, monochrome will check whether it fulfills or rejects, and will log any rejection error. It will also automatically send an error message to the user, if appropriate.

As an example, note how the above **Hello World** command returns the result of ```bot.createMessage(msg.channel.id, 'Hello World!')```. The result of the createMessage function is a promise that fulfills if the message is successfully sent to Discord, or rejects if it is not (for example if there's a timeout, or if the bot doesn't have permission to send messages in that channel). By returning that promise, we take full advantage of monochrome's automatic error handling and logging.

If a command returns nothing (and does not throw an error), monochrome assumes that it executed successfully.

### Command extensions

Command extensions are an alternative to command arguments and command aliases, and may be more convenient in some cases.

As an example, consider a bot!translate command. If someone says "bot!translate German is fun", do they want to translate "German is fun" or do they want to translate "is fun" into German?

You might consider having separate commands like bot!translategerman, bot!translatefrench, bot!translateitalian, etc. Or you can use command extensions and have all of those invoke one command. This is especially useful if you do not know or do not want to list all of the languages that your translation API provides.

Here is how command extensions can be used in this scenario to respond to both bot!translategerman and bot!translatefrench:

```js
module.exports = {
  commandAliases: ['translate'],
  uniqueId: 'translate',
  action(bot, msg, suffix, settings, extension) {
    if (extension === 'french') {
      return msg.channel.createMessage(translateFrench(suffix))
    } else if (extension === 'german') {
      return msg.channel.createMessage(translateGerman(suffix))
    }
  },
  canHandleExtension(extension) {
    return extension === 'french' || extension === 'german';
  }
};
```