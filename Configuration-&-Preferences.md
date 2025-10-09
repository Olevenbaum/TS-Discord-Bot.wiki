The template uses two different files for configuration and preferences: [`configuration.json`]() and [`paths.json`](). Both of them are stored in the [`configuration` directory]().

If you're planning to use the template as is, you can just ignore the [`paths.json` file](), since the only purpose of this file is storing all paths to different directories. More on that can be found in [this paragraph](#`paths.json`).

The [`configuration.json` file]() is much more interesting. This is where you need to provide your bot's data and change the behavior of your bot. Since your bot's data is critical and should never be published, the file is not included in the repository. You need to add it yourself. For more information, you can check out [this paragraph](#`configuration.json`)

## `configuration.json`

This template is designed to work by just making changes to the `configuration.json` file.
This file is not included in the repository, because all the critical data as the bot token are stored there as well, which you do not want to publish. It has to be added manually in the [`configuration` folder](https://github.com/Olevenbaum/Discord-Bot-Template/tree/main/configuration). When creating this file, make sure to include all of the [required properties](#required-properties) down below.

For autocomplete and validating the `configuration.json` file a JSON schema has been set up. Please don't remove the `$schema` entry. The `configuration.json` file will warn you, if there are any unknown keys, wrong types or anything else. These warnings wont stop you from starting the application, but keep in mind, that errors might occur while executing.

**Note:**
All properties are explained in the next two paragraphs only. If you want to see some examples of the properties or even a complete `configuration.json` file (without specific data filled in for bots), head down to the [example paragraph](#examples).

### Required properties

#### `applications`

|||
|:-|:-:|
|Optional|no|
|Type|object or array|
|Default|-|


In the `applications` property you want to provide at least one or even multiple sets of bot data. If there is only one bot you want to add, you can set this property to an object including the three properties listed down below. If you have multiple bots you want to manage with this template, use an array including an object with the properties listed down below for each of them.

Required properties of every bot object:
- `applicationId`: your bots application ID
- `public key`: your bots public key
- `token`: your bots token

All of the properties can be obtained from the [Discord Developers website](https://discord.com/developers).
The values are validated against a RegEx (regular expression). If they don't match the pattern, a warning will be shown.

**Important:**
We can't be held responsible for your data! Keep your token secure, as anyone with access to it will have full control over your bot. If you suspect that your token has been compromised, change it immediately on the [Discord Developers Website](https://discord.com/developers).

## Optional properties

To further configure this template to make it fit your bot (or bots) best, you can add the following optional properties to the `configuration.json` file:

### `enableApplicationIteration`

|||
|:-|:-:|
|Optional|yes|
|Type|boolean|
|Default|false|

This property states whether you want to log in on any cost when starting the application. When enabled, the application will try to log in the next bot when one login process fails due to an invalid token.
Read the page on [providing multiple bots](https://github.com/Olevenbaum/Discord-Bot-Template/wiki/Providing-multiple-bots) for more detailed information.

### `enableBlockedUsers`

|||
|:-|:-:|
|Optional|yes|
|Type|boolean|
|Default|false|

If there are users who you don'tt want to interact with your bot (anymore), this property allows you to use the [`blockedUsers.json` file](https://github.com/Olevenbaum/Discord-Bot-Template/tree/main/resources/blockedUsers.json) in the `resources` directory.
Read the page on [blocked users](https://github.com/Olevenbaum/Discord-Bot-Template/wiki/...) for mo``re detailed information.

### `enableBotInteraction`

|||
|:-|:-:|
|Optional|yes|
|Type|boolean|
|Default|false|

This option allows you to decide whether other bots can use features of your bot application.

### `notifications`

|||
|:-|:-:|
|Optional|yes|
|Type|boolean, number or object|
|Default|false|

The template allows you to receive notifications about specific events of your bot. Notifications are sent to the bots owner or the whole team if it is owned by a team on [Discord](https://discord.com).
For more detailed information read the page on [notifications](https://github.com/Olevenbaum/Discord-Bot-Template/wiki/notifications).

## Examples