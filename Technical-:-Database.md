Under the hood, aido uses [Objection.js](https://vincit.github.io/objection.js/) as its ORM, which itself uses [knex](http://knexjs.org/) as a query builder and SQL client.

You can use the [persistentStorage init configuration option](https://github.com/aidojs/aido/wiki/API-%3A-Init-configuration-options#aido-application-setup) to specify either the path to an SQLite database, or the connection to a MySQL or PostgreSQL server. Please refer to [the knex documentation](http://knexjs.org/#Installation-client) for the exact configuration options to use there.

## The database object

The database object is exposed :

- on the [aido object](https://github.com/aidojs/aido/wiki/API-%3A-Aido-object) as `aido.koaApp.context.database`
- on the [Slash class](https://github.com/aidojs/aido/wiki/API-%3A-The-Slash-class#properties) as `this.database`
- as an argument when calling the [plugin methods]() `extendDb`, `initPlugin` and `getHelpers`

It contains the following :

* **knex** (_Object_) : The knex instance, connected to your database
* **Model** (_Class_) : The Objection Model class, bound to the knex instance
* **createTable** (_function_) : A convenience function to create a table in the database if it doesn't already exist. It takes 2 arguments :
  * **tableName** (_String_) : The name of the table
  * **callback** (_function_) : A [knex-style schemaBuilder callback](http://knexjs.org/#Schema)
* **Oauth** (_Model_) : The model for the Oauth database table
* **Session** (_Model_) : The model for the Session database table

## Extending the aido database

While aido uses Objection/knex internally, you are free to use any ORM and database system you want in your application. You can also choose to extend the aido database with new tables related to your application.

In this case we recommend the following methodology :

```javascript
// Create an Objection Model
// (https://vincit.github.io/objection.js/guide/models.html#examples)
const { Model } = require('objection')

class Test extends Model {
  // ...
}

// Create the table in the database using the createTable helper
await createTable('test', (table) => {
  // http://knexjs.org/#Schema
  table.increments('id').primary()
})

// Bind the knex instance to your Model (this is necessary so that Objection knows what database driver to use for the model)
Test.knex(database.knex)
// Expose the new model on the database object
database.Test = Test

// You can now use this model in your Slash class
class SomeSlash extends Slash {
  async someAction() {
    await this.database.Test.findById(1)
  }
}
```