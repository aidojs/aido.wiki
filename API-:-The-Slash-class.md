The `Slash` class is the core of aido functionality. Each of the slash commands configured on your Slack application should be attributed to a class in your aido application, which you will have extended from `Slash`.

Basically if you have this in your Slack application :

![Slash commands screenshot]()

You should have the following code in your project :

```javascript
const { Slash } = require('aido')

class Todo extends Slash {
  init() { ... }
  initState() { ... }
}

class Number extends Slash {
  // ...
}

aido.init({
  slash: {
    todo: Todo,
    number: Number,
  }
})
```
## Hooks

Hooks are methods which will be executed by Aido in a certain sequence [during a request's lifecycle](https://github.com/aidojs/aido/wiki/Technical-:-Request-life-cycle). You can overload them to inject operations at various stages of the life-cycle. As indicated, some hooks will only execute if the request is a Slash or an Action.

**init** (_function_) : **All requests**

**initState** (_function_) : **All requests**. This hook is executed when no session could be found for a user and a command. It will create the starting state for this new session. As such, it must return a JSON-serializable **object**.

**handleText** (_function_) : **Slash only**

**preAction** (_function_) : **Action only**

**postAction** (_function_) : **Action only**

## Methods

**setView** (_function_) : Sets the view that must be rendered. Equivalent to writing `this.view = 'name'`.

* **view** (_String_) : The name of the view

***

**requestNewView** (_function_) : Allows you to request a new view instead of refreshing the existing one :

* When responding to a slash command, the default is to send back an ephemeral message to the user. `requestNewView` tells aido to send the response as an IM to this user (if `this.private`) or a public message in the same channel.

* When responding to an action, the default is to refresh the previous view. `requestNewView`forces the response to be sent as a new message.

## Properties

**state** (_Object_) : The current state of your user's session with this command. In general this is the information you will use to render your view.

**persistentState** (_Boolean_) : Whether the aido application should persist sessions in database. If set to `false`, then the sessions will only exist in memory and will be lost at every server restart.

***

**bot** (_Object_) : The Slack API client used internally by aido. It is an instance of the [Slack NPM package](https://www.npmjs.com/package/slack), and mirrors the Slack API structure.

For example, to call the [team.info API endpoint](https://api.slack.com/methods/team.info) with the `team` parameter `CXXXXX`, you can use `this.bot.team.info({ team: 'CXXXXX' })`.

***

**isMultiConversation** (_Boolean_) : `true` if the Slash is rendering in a [multi-party conversation](https://github.com/aidojs/aido/wiki/Technical-:-Multi-party-conversations).

**isOriginator** (_Boolean_) : In a [multi-party conversation](https://github.com/aidojs/aido/wiki/Technical-:-Multi-party-conversations), will be `true` if the **action** has been done by the originator of the conversation.

***

**database** (_Object_) : The database object of your aido application. Please refer to the [database](https://github.com/aidojs/aido/wiki/Technical-:-Database) page for further informations.

***

**command** (_String_) : The slash command which was sent by the user (without the `/`)

**channel** (_String_) : The ID of the channel where this interaction is happening (`CXXXXXX`)

**trigger** (_Object_) : Details on the interaction that triggered the slash :

* **trigger.team** (_String_) : In a multi-tenant application, the ID of the team (`TXXXXXX`)
* **trigger.channel** (_String_) : equivalent to `this.channel`
* **trigger.text** (_String_) : equivalent to `this.text`
* **trigger.slash** (_String_) : equivalent to `this.command`

***

**text** (_String_) : Returns the text accompanying a slash command. For example if the user types `/somecommand some text` in their Slack client, `this.text` will contain `'some text'`.

**args** (_Array_) : Returns the text accompanying a slash command, as an array split by spaces. For example if the user types `/somecommand some text` in their Slack client, `this.args` will contain `['some', 'text']`.

**subCommand** (_String_) : Convenience getter for the first element in `this.args`. For example if the user types `/git commit -m "test"`, `this.subCommand` will contain `'commit'`.

***

**private** (_Boolean_) : If `true`, then the response will be sent to the user either as an ephemeral message, or as a private message. If `false`, then it will be sent as a public message on the channel where the interaction originated. **Defaults to true**.

**noView** (_Boolean_) : If `true`, then no response will be sent to the user. You may still execute database operations, or [even trigger other slashes now or in the future](https://github.com/aidojs/aido/wiki/API-:-Emitters). **Defaults to false**.