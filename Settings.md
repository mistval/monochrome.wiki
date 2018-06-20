This article describes how to configure and interact with settings. Settings are persisted using [node-persist](https://www.npmjs.com/package/node-persist) by default, although it's also possible to substitute your own persistent storage solution (mongo, redis, etc).

Settings can be changed on a per-user, per-channel, or per-server basis (by default). User settings take precedence over channel settings, and channel settings take precedence over server settings.

For example, if a setting's default value is true, you can set it to false server-wide. You can then set it to true in Channel A. And User B might set it to true as a user setting. If the command is invoked in Channel A, the setting value will be true. If it's invoked in other channels by anyone except User B, it will be false. If it's invoked anywhere by User B, it will be true.

# Creating settings

Settings can be defined in a settings file, a path to which you should pass into the monochrome constructor as demonstrated in the [Configuration article](https://github.com/mistval/monochrome/wiki/Configuration).

A brief example of a settings file is below. An example of one being used in production can be found [here](https://github.com/mistval/kotoba/blob/master/src/user_settings.js).

```js
const { SettingsConverters, SettingsValidators } = require('monochrome-bot');

module.exports = [
  {
    userFacingName: 'Fun', // This is the name of the category. The user will see it if they use the settings command.
    children: // The children can be other categories, or they can be settings, or a mixture thereof.
    [
      {
        userFacingName: 'Countdown start',
        description: 'This setting controls what number I\'ll count down from when you use the bot!countdown command.',
        allowedValuesDescription: 'A number between 1 and 20 (in seconds)',
        uniqueId: 'fun/countdown_start',
        defaultUserFacingValue: '16', // The default user facing value should be a string (even if the internal value is a number or something else)
        convertUserFacingValueToInternalValue: SettingsConverters.stringToFloat, // Provide a function to convert the user facing value to an internal value that you want to use in your bot code. The function can be async.
        convertInternalValueToUserFacingValue: SettingsConverters.toString, // Provide a function to convert the internal value to a userFacingValue to display to the user. The function can be async.
        validateInternalValue: SettingsValidators.createRangeValidator(1, 20), // Provide a function that takes an internal setting value and returns true for valid, or false for invalid. The function can be async.
      },
    ]
  }
];
```

The settings file is an array of settings and settings categories. A settings category can have children: either other categories, or settings. The [example settings command](https://github.com/mistval/monochrome-demo/blob/dev/commands/settings.js) will read these and display them in a navigable hierarchy and the settings module will take care of validating, storing, and retrieving settings.

## Settings category properties

**userFacingName** (required): A name for the category that the user will see.  
**children** (required): An array of child categories, settings, or a mixture thereof.

## Setting properties

**userFacingName** (required): A name for the setting that the user will see.  
**uniqueId** (required): A unique ID that no other setting has.   
**description** (required): A description of the setting that the user will see.  
**allowedValuesDescription** (required): A description of what values are allowed for the setting.  
**defaultUserFacingValue** (required): The default user-facing value for the setting (must be a string)  
**convertUserFacingValueToInternalValue** (required): A function that converts a user facing value into an internal value that you want to store and use internally. Can be async.  
**convertInternalValueToUserFacingValue** (required): A function that converts an internal value into the user facing value that should be shown to the user. Can be async.  
**validateInternalValue** (required): A function that returns false if passed an invalid internal value, true if passed a valid internal value. Can be async. Note that when a user sets a setting, conversion happens before validation, so your converter should not assume that the value is valid. If the value is invalid, your converter can return something like, for example, Number.NaN, and your validator can then check that the value passed in does not equal Number.NaN.  
**userSetting** (optional, default true): A boolean value specifying whether this setting is allowed to be set as a user setting.  
**channelSetting** (optional, default true): A boolean value specifying whether this setting is allowed to be set as a channel setting.  
**serverSetting** (optional, default true): A boolean value specifying whether this setting is allowed to be set as a server setting.  
**updateSetting** (optional): A function to update the setting in storage. Described in more detail below.  
**getInternalSettingValue** (optional): A function to retrieve the setting value from storage. Described in more detail below.

### updateSetting(persistence, settingUniqueId, serverId, channelId, userId, newInternalValue, settingScope)

When a user updates a setting, this function will be called and is expected to store the setting such that it is retrievable by the getInternalSettingValue function (described below).

The settingScope is one of the three values of the SettingsScope enum. Those are: **SettingsScope.SERVER**, **SettingsScope.CHANNEL**, **SettingsScope.USER**. That enum is available with ```const SettingsScope = require('monochrome-bot').Settings.SettingsScope```. It represents where the setting should be applied: to the entire server, to just the channel, or to just the user.

### getInternalSettingValue(persistence, setting, serverId, channelId, userId)

This function, if provided, should retrieve the value of the setting passed in. The userId, channelId, and serverId arguments tell you whose setting value should be retrieved and where. This function can be async.

# Getting and setting settings

The settings object can be accessed via the getSettings() method on the [monochrome instance](https://github.com/mistval/monochrome/wiki/The-monochrome-object). It provides the following functions:

### async getInternalSettingValue(settingUniqueId, serverId, channelId, userId)

Get the internal setting value for a setting uniqueId. Pass in the server ID, channel ID, and user ID where the request originated to get the setting value specific to that context.

### async getUserFacingSettingValue(settingUniqueId, serverId, channelId, userId)

Get the user-facing setting value for a setting uniqueId. Pass in the server ID, channel ID, and user ID where the request originated to get the setting value specific to that context.

### async setServerWideSettingValue(settingUniqueId, serverId, newUserFacingValue, userIsServerAdmin)

Set a setting value server-wide for the given server ID. Any channel specific values for this setting will be overwritten, but user settings will remain in place. This returns a SettingStatus object (described below).

### async setChannelSettingValue(settingUniqueId, serverId, channelId, newUserFacingValue, userIsServerAdmin)

Set a setting value for a specific channel in a server. This returns a SettingStatus object (described below).

### async setUserSettingValue(settingUniqueId, userId, newUserFacingValue)

Set a setting value for a single user. This returns a SettingStatus object (described below).

## SettingStatus

A SettingStatus is returned for attempts to change a setting. It looks like this:

```js
{
    accepted: true, // True if the update was accepted, false if rejected.
    reason: rejectedReason, // A value from the UpdateRejectionReason enum. The reason why the update was rejected. Only present if accepted is false.
    newUserFacingValue: newUserFacingValue, // Only present if accepted is true.
    newInternalValue: newInternalValue, // Only present if accepted is true.
    setting: settingNode, // Only present if a setting was found for the given setting uniqueId.
    nonExistentUniqueId: settingUniqueId, // Only present if no setting was found for the given setting uniqueId.
    rejectedUserFacingValue: rejectedUserFacingValue, // Only present if the update was rejected because the new setting value is invalid.
}
```

The UpdateRejectionReason enum can be accessed with ```const UpdateRejectionReason = require('monochrome-bot').Settings.UpdateRejectionReason```. Its values are:

```js
const UpdateRejectionReason = {
  NOT_ADMIN: 'not admin',
  INVALID_VALUE: 'invalid value',
  SETTING_DOES_NOT_EXIST: 'that setting doesn\'t exist',
  NOT_ALLOWED_IN_SERVER: 'that setting cannot be set per-server',
  NOT_ALLOWED_IN_CHANNEL: 'that setting cannot be set per-channel',
  NOT_ALLOWED_FOR_USER: 'that setting cannot be set per-user',
};
```
