This article describes the monochrome object and the functions available on it.

### Constructor

The constructor takes an options argument. You must provide a bot token. The other options are optional. See the [Configuration article](https://github.com/mistval/monochrome/wiki/Configuration) for a complete example of constructing the monochrome object.

### connect()

Instruct the bot to connect to Discord. This function takes no arguments.

### getErisBot()

Get the Eris client object. After constructing monochrome, you can get the Eris client and do things like subscribe to events on it. This function takes no arguments. See the [Eris documentation](https://abal.moe/Eris/docs/Client) for more info.

### getLogger()

Get the logger (link placeholder). This function takes no arguments.

### getNavigationManager()

Get the navigation manager (link placeholder). This function takes no arguments.

### getPersistence()

Get the persistence manager (link placeholder). This function takes no arguments.

### getSettings()

Get the settings manager (link placeholder). This function takes no arguments.

### getConfig()

Get the options that monochrome was initialized with. This includes options that were omitted and thus given default values. This function takes no arguments.

### getCommandManager()

Get the command manager (link placeholder). This function takes no arguments.

### reload()

Reload commands, message processors, and settings. This function is used by the [example reload command](https://github.com/mistval/monochrome-demo/blob/master/commands/reload.js). You can add/remove/edit commands and then reload them without bringing the bot offline.