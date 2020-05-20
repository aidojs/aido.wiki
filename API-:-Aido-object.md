The `aido` object is returned when you `require('aido')`. It contains the necessary methods for initializing and starting your aido server, as well as access to needed aido components :

```javascript
module.exports = {
  Slash,

  init,
  start,

  helpers,
  registerSlash,
  registerView,
  emitSlash,
  emitAction,

  koaApp,
  koaRouter,
}
```

***

**Slash** (_Class_) : The Slash class that you will extend to create your Slash commands. Please visit [the Slash page](https://github.com/aidojs/aido/wiki/API-%3A-The-Slash-class) for complete reference.

***

**init** (_function_) : The function used to initialize your aido server. It takes the following arguments :

* **options** (_object_) : The configuration options of your aido server. Please refer to [the init page](https://github.com/aidojs/aido/wiki/API-%3A-Init-configuration-options) for complete reference of the options.

***

**start** (_function_) : The function used to start your aido server. It takes the following arguments :

* **port** (_Number_) : The port on which to listen. Defaults to **3000**.

***

**helpers** (_object_) : Plugins can provide methods and variables for use in the global context of your application. They will be exposed by the `aido.helpers` object, under the plugin's name :

```javascript
aido.init({
  // ...
  plugins: [somePlugin],
  // ...
})

const someValue = aido.helpers['some-plugin'].someValue
aido.helpers['some-plugin'].someMethod(someValue)

```

***

**registerSlash** (_function_) : If for some reason you cannot initialize all your Slashes before initializing the aido server, you can register them manually at a later point in time with this helper. It takes the following arguments :

* **name** (_String_) : The name of your Slash
* **slash** (_Slash_) : Your extended Slash class

**registerView** (_function_) : You can also register views manually, for example if you want to provide them as a string instead of having them in a separate `.pug` file. It takes the following arguments :

* **name** (_String_) : The name of your view
* **template** (_String_) : The pug template of your view

***

**emitSlash** (_function_) : This helper allows you to trigger a Slash command for a user, emulating this particular user typing `/somecommand` in their Slack client. Please refer to [the emitters page](https://github.com/aidojs/aido/wiki/API-:-Emitters) for complete reference.

**emitSlash** (_function_) : This helper allows you to trigger an action for a user, emulating this particular user clicking on a button or submitting a Dialog form on a particular view. Please refer to [the emitters page](https://github.com/aidojs/aido/wiki/API-:-Emitters) for complete reference.

***

**koaApp** (_object_) : This is the [koa](https://koajs.com/) application underlying your aido server.

**koaRouter** (_object_) : This is the [koa-router](https://github.com/ZijianHe/koa-router) underlying your aido server. You can use it to declare new routes on your server for serving static files or whatever fits your needs.