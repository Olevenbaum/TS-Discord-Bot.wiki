The template uses two different types of configuration:  
there are preferences you can use to make your bot behave in ways you like and there are more fundamental settings, that should only be changed, if you want to change the structure of the template. Most of the interesting preferences are stored in [`configuration.json`](), the other settings are stored in [`paths.json`](). Both of them are stored in the [`configuration` directory](), but the location of the [`configuration.json` file]() can actually be changed in the [`paths.json` file](). There are a few other settings, you could change in the main file [`start.ts`](), but we advise to keep this file unchanged.

If you're planning to use the template as is, you can just ignore the [`paths.json` file](), since the only purpose of this file is storing all paths to different directories. More on that can be found in [this paragraph](#paths.json).

The [`configuration.json` file]() is much more interesting. This is where you need to provide your bot's data and change the behavior of your bot. Since your bot's data is critical and should never be published, the file is not included in the repository. You need to add it yourself. For more information, you can check out [this paragraph](#`configuration.json`)

## `configuration.json`

As already described above, this file is not included in the repository, because all the critical data (e.g. the bot's token) is stored there, which you do not want to publish. It has to be added manually in the [`configuration` directory](). When creating this file, make sure to include all of the [required properties]().

For autocompleting and validation a JSON schema has been set up. This can help you creating your [`configuration.json` file]() by showing warnings if anything doesn't match up with the expected value or unknown keys. If you want to make use of that, make sure to add `"$schema": "./schema.json"` to your [`configuration.json` file](). The warnings wont stop you from starting the application, but keep in mind, that errors might occur during execution if ignored.

**Note:**
All properties will be explained in the next two paragraphs. If you want to see some examples of the properties or even a complete [`configuration.json` file]() (without specific data filled in for bots), head to the [examples]().

### Required properties

#### `applications`

In the `applications` property you want to provide at least one or even multiple sets of bot data. If there is only one bot you want to add, you can set this property to an object including the three properties listed down below. If you have multiple bots you want to manage with this template, use an array including an object with the properties listed down below for each of them.

Required properties of every bot object:
- `applicationId`: your bots application ID
- `public key`: your bots public key
- `token`: your bots token

All of the properties can be obtained from the [Discord Developers website](https://discord.com/developers).
The values are validated against a RegEx (regular expression). If they don't match the pattern, a warning will be shown.

**Important:**
We can't be held responsible for your data! Keep your token secure, as anyone with access to it will have full control over your bot. If you suspect that your token has been compromised, change it immediately on the [Discord Developers Website](https://discord.com/developers).

### Optional properties

To further configure this template to make your bot behave like you want it to, you can add the following optional properties to the [`configuration` file]():

#### `enableBlockedUsers`

- Type: Boolean
- Default: `false`

If there are users who you don't want to interact with your bot (anymore), this property allows you to use the [`blockedUsers.json` file]() in the [`resources` directory]().
Read the page on [blocked users]() for more detailed information.

### `enableBotInteraction`

- Type: Boolean
- Default: `false`

This option allows you to decide whether other bots can use features of your bot.

#### `enableBotIteration`

- Type: Boolean
- Default: `false`

This property states whether you want to log in on any cost when starting the application. When enabled, the application will try to log in the next bot when one login process fails due to an invalid token.
Read the page on [providing multiple bots]() for more detailed information.

### `notifications`

- Type: Boolean, Number or Object
- Defaul: `false`

The template allows you to receive notifications about specific events of your bot. Notifications are sent to the bots owner or the whole team if it is owned by a team on [Discord](https://discord.com).
For more detailed information read the page on [notifications]().

### `paths.json`

As the name already gives away: in this file paths to all the different directories of things like application commands, message components, interaction types and much more are stored. There is no need to change those; you can just keep them and everything should work as intended.