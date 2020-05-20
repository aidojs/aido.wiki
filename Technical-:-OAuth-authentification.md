There are two types of Slack applications, which require a different set of credentials to connect to Slack :

- Single-tenant : this is the default setup for a Slack application which has not been distributed. It only exists on the workspace where you created it, and can only be used in this workspace.
- Multi-tenant : this is the setup for a Slack application which aims to be distributed to several workspaces. Administrators can install this app to their workspace by using the **Shareable URL** in the **Manage Distribution** page of your application.

## Single-tenant application

To authenticate as a single-tenant application, you only need to provide the `appToken` [init configuration option](https://github.com/aidojs/aido/wiki/API-:-Init-configuration-options#oauth--tokens). You will find it in the **OAuth & Permissions** page of your Slack application, under the name **Bot User OAuth Access Token**. (_Don't forget to install the app to your workspace if this is not already the case_)

```javascript
aido.init({ appToken: 'xoxb-XXXXXXX-XXXXXXXXXXX' })
```

## Single-tenant application with legacy scopes

New applications created on Slack will always have the new **Granular scopes**. For older applications, you can check if they use legacy scopes by going to their page (https://api.slack.com/apps/AXXXXXX) and looking for the **Update to granular scopes** link in the **Tools** section of the navigation menu on the left.

If this is the case, you will have 2 tokens displayed in the **OAuth & Permissions** page. We recommend using the **OAuth Access Token** (`xoxp-XXXXXX-XXXXXXXXXXX`) as an `appToken`.

If you want to make use of [multi-party conversations](https://github.com/aidojs/aido/wiki/Technical-:-Multi-party-conversations) on a legacy scopes application, you should add an additional `botToken` init configuration option, containing the `xoxb` **Bot User OAuth Access Token**.

⚠️ _Legacy scopes are not recommended as they can be deprecated by Slack at any point in time. We recommend updating to **Granular scopes**_.

## Multi-tenant application

In a multi-tenant application, aido will use a different token for each workspace it is installed on. The tokens are managed internally by aido, using the `Oauth` database table.

The workflow is pretty simple, and entirely automated by aido :

- The user installs the application on their workspace through the **Shareable URL** in the **Manage Distribution** page of your application
- They are redirected to the `/authorize` route on your server, which requests the OAuth token
- The OAuth token is stored in the database

The required credentials which must be provided as [init configuration options](https://github.com/aidojs/aido/wiki/API-:-Init-configuration-options#oauth--tokens) are :

* **clientId** (_String_) : Found in the **Basic Information** page of your Slack application
* **clientSecret** (_String_) : Found in the **Basic Information** page of your Slack application

If an OAuth token is revoked for any reason, or removed from aido's internal database, the users session will not be lost. However, an administrator of the workspace in question will have to reinstall your application in it.