Plugins are a way to augment your aido application by extending its database, adding methods and properties to the Slash class, or exposing helpers to other plugins and Slashes.

They are recommended because they allow you to reuse parts of your code in different slashes and organize your code in separate concerns. In general we recommend separating :

* aido-related code (such as manipulating the view and state) in your extended **Slash class**
* domain-related code (such as manipulating your application's database, external APIs etc...) in **plugins**

## Plugin factory

A plugin is a function which returns a standard plugin object containing its name and any of 4 **plugin hooks**.

```javascript
function pluginFactory() {
  return {
    name: 'my-plugin',
    // Plugin hooks
    slashFactory: () => {},
    extendDb: () => {},
    initPlugin: () => {},
    getHelpers: () => {},
  }
}
```

### Arguments

The plugin factory will be called with the following arguments :

```javascript
pluginFactory(koa, utils)
```

* **koa** (_Object_)
* **koa.router** (_Object_) : This is the [koa-router](https://github.com/ZijianHe/koa-router) underlying your aido server. You can use it to declare new routes on your server for serving static files or whatever fits your needs.
* **koa.app** (_Object_) : This is the [koa](https://koajs.com/) application underlying your aido server
* **koa.app.context** (_Object_) : The koa base context for all queries
* **koa.app.context.options** (_Object_) : The [init configuration options](https://github.com/aidojs/aido/wiki/API-%3A-Init-configuration-options) of the aido application
* **koa.app.context.database** (_Object_) : The [database object](https://github.com/aidojs/aido/wiki/Technical-:-Database) of the aido application
* **koa.app.context.bot** (_Object_) : The Slack API client (see [here](https://github.com/aidojs/aido/wiki/API-:-The-Slash-class#properties) for more information)

***

* **utils** (_Object_) : A collection of utilities to interact with your aido instance
* **utils.registerSlash** (_function_) : Used to register a new Slash command. See [here](https://github.com/aidojs/aido/wiki/API-%3A-Aido-object) for reference
* **utils.registerView** (_function_) : Used to register a new view. See [here](https://github.com/aidojs/aido/wiki/API-%3A-Aido-object) for reference
* **utils.emitSlash** (_function_) : Manually trigger a Slash command on a user. See [here](https://github.com/aidojs/aido/wiki/API-:-Emitters#methods) for reference
* **utils.emitAction** (_function_) : Manually trigger an action on a user. See [here](https://github.com/aidojs/aido/wiki/API-:-Emitters#methods) for reference
* **utils.helpers** (_Object_) : Helpers exposed by other plugins (see below)
* **utils.middleware** (_Object_)
* **utils.middleware.checkToken** (_function_) : This is the koa middleware used to validate that a request comes from the Slack application, using the Signing Secret or Verification Token. Please refer to [the source code](https://github.com/aidojs/aido/blob/master/lib/middleware/checkToken.js) if you intend to use it.
* **utils.middleware.initSlash** (_function_) : This is the koa middleware used to instantiate the Slash command and execute its hooks in sequence. Please refer to [the source code](https://github.com/aidojs/aido/blob/master/lib/middleware/initSlash.js) if you intend to use it.