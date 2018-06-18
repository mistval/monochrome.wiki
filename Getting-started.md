This article explains how to create a bot and get it into your server and responding to your commands.

### 1. Creating a bot account

To run a bot, you must first create a bot account. You can do that by [creating a Discord application](https://discordapp.com/developers/applications/me) and then adding a bot user to your application. Note the values of your application's **client ID** and your bot's **token**.

### 2. Cloning the demo repo

The easiest way to get started with monochrome is to clone the demo repo. It is a fully functioning bot and all you need to do to get it online is add your bot token and run it. You can then remove the example commands that you don't want, and write your own commands.

```git clone https://github.com/mistval/monochrome-demo```

### 3. Getting your bot online

Once you have cloned the demo repo, open the **bot.js** file and add your bot token to the constructor arguments. Then run ```npm ./``` to start the bot.

### 4. Adding your bot to your server

Substitute your client ID into this link, and open it in a web browser to add your bot: https://discordapp.com/oauth2/authorize?client_id=YOUR_CLIENT_ID&scope=bot

The bot should now appear online and in your server. Mention it, and it will tell you how to invoke its help command.