So, now you have your Aido server quietly listening on port 3000, but it is not yet capable of communicating with Slack. For this, you will need two additional parts which are a tunnel to your local server, and a properly configured Slack application.

## Configuring a tunnel

The Slack servers need a way to contact your Aido server whenever the end user interacts with your Slack application, be it by typing in a slash command, or clicking a button in a view. This is achieved with a tunnel, which is a piece of software that routes a publicly accessible URL to the local port your Aido server is listening on.

Common services for these purposes include [`ngrok`](https://ngrok.com/) and [`localtunnel`](https://localtunnel.github.io/www/).

Whichever service you choose, when you start your tunnel it will respond with a unique URL such as `https://xxxxxx.localtunnel.me`. Keep this unique URL handy, you will need it in the next step.


## Configuring your Slack application


👉 Start by creating your new application by going here : https://api.slack.com/apps?new_app=1

👉 Go to **Interactivity & Shortcuts** in the side menu
- Toggle **Interactivity** on
- In **Request URL**, copy your unique URL appending `action` at the end : `https://xxxxxx.localtunnel.me/action`

👉 Go to **Slash commands** and **Create New Command**
- In **Request URL**, copy your unique URL appending `slash` at the end : `https://xxxxxx.localtunnel.me/slash`

👉 Go to **Oauth & Permissions**
- Section **Scopes** sub-section **Bot Token Scopes**
- Add the OAuth scopes that you require. The minimum required for a typical Aido application are : `chat:write`, `commands` and `users:read`
- Click **Install App to Workspace** to get your Oauth tokens


## Configuring your Aido server


Now we just need to plug our Aido server to the newly created Slack application. We do this by adding the necessary tokens to the aido [init configuration option](https://github.com/aidojs/aido/wiki/API-%3A-Init-configuration-options#oauth--tokens). Remember to avoid having authentication secrets in your codebase if it is stored in public repositories !

```javascript
aido.init({
  // ...
  signingSecret: "xxxxxxxxxxxx", // Accessible in the "Basic information" tab
  appToken: "xoxb-xxxxxxxxxxxx-xxxxxx", // "Bot User OAuth Access Token" in the "Oauth & Permissions" tab
  // ...
})
```