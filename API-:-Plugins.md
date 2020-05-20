Plugins are a way to augment your aido application by extending its database, adding methods and properties to the Slash class, or exposing helpers to other plugins and Slashes.

They are recommended because they allow you to reuse parts of your code in different slashes and organize your code in separate concerns. In general we recommend separating :

* aido-related code (such as manipulating the view and state) in your extended **Slash class**
* domain-related code (such as manipulating your application's database, external APIs etc...) in **plugins**

Plugins are always initialized in the order they are placed in the `plugins` [init configuration option](https://github.com/aidojs/aido/wiki/API-%3A-Init-configuration-options#aido-application-setup).

## Plugin factory

A plugin is a function which returns a standard plugin object containing its name and any of 4 **plugin hooks**.

```javascript
function pluginFactory(koa, utils) {
  return {
    name: 'my-plugin',
    // Plugin hooks
    extendDb: () => {},
    initPlugin: () => {},
    getHelpers: () => {},
    slashFactory: () => {},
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
* **koa.app.context.database** (_Object_) : The [database object](https://github.com/aidojs/aido/wiki/Technical-:-Database#the-database-object) of the aido application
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

### Return value

The plugin factory is expected to return a standard plugin object, containing the following. Plugin hooks can be either synchronous or asynchronous functions, and are executed when the server starts, in the order they appear in :

```javascript
return {
  name: 'myPlugin',
  // Plugin hooks
  extendDb: () => {},
  initPlugin: () => {},
  getHelpers: () => {},
  slashFactory: () => {},
}
```

* **name** (_String_) : The name of your plugin. This will be used as a namespace for any helpers exposed by the plugin (in this case, `utils.helpers.myPlugin.someHelper`)
* **extendDb** (_function_) : You may use this hook to perform any required database preparation, such as [creating tables](https://github.com/aidojs/aido/wiki/Technical-:-Database#extending-the-aido-database) and provisioning your models. It is executed with the following argument :
  * **database** (_Object_) : The [database object](https://github.com/aidojs/aido/wiki/Technical-:-Database) of the aido application
* **initPlugin** (_function_) : You may use this hook to perform any initialization task of your plugin. It is executed with the following argument :
  * **database** (_Object_) : The [database object](https://github.com/aidojs/aido/wiki/Technical-:-Database) of the aido application
* **getHelpers** (_function_) : You may use this hook to provide helpers methods and properties for other plugins to use. The return of this function will be exposed in `utils.helpers.myPlugin`. It is executed with the following argument :
  * **database** (_Object_) : The [database object](https://github.com/aidojs/aido/wiki/Technical-:-Database) of the aido application
* **slashFactory** (_function_) : You may use this hook to extend the base Slash class with new methods and properties. It must return a javascript Class. It is executed with the following argument :
  * **oldSlash** (_Class_) : The original Slash. Please note that at this point it might have already been extended by previous plugins, so any methods and properties added by these plugins are already available.

```javascript
function slashFactory(oldSlash) {
  // Extend the oldSlash class
  class Slash extends oldSlash {
    // Add a method to it
    newMethod {
      // ...
    }
  }
  // Return the extended Slash class
  return Slash
}
```

## Examples

Don't hesitate to read the source code of the [polls example project](https://github.com/aidojs/aido/blob/master/examples/polls/plugins/polls.js) for a simple example.

You can also check the following aido plugins for more specific use cases :

- [aido-emitters](https://github.com/aidojs/aido-emitters/blob/master/lib/index.js) : adds Slash methods
- [aido-graphql](https://github.com/aidojs/aido-graphql/blob/master/lib/index.js) : adds Slash methods and helpers
- [aido-hook](https://github.com/aidojs/aido-hook/blob/master/lib/index.js) : adds a route to the koa router
- [aido-cron](https://github.com/aidojs/aido-cron/blob/master/lib/index.js) : extends the aido database, adds Slash methods and helpers