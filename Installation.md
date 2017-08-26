<div align="center">
<img src="https://raw.githubusercontent.com/zulip/zulipbot/wiki/wiki/installation-header.png" alt="Installation" style="display:block">
<br><br>
</div>

In the instructions below, your copy of the **zulipbot** software will be referred to as **@zulipbot**.

## Prerequisites
Before you get started, make sure you have:
 * [installed](https://git-scm.com/book/en/v2/Getting-Started-Installing-Git) and [configured](https://git-scm.com/book/en/v2/Getting-Started-First-Time-Git-Setup) Git on your local machine
 * [installed](https://docs.npmjs.com/getting-started/installing-node) Node.js (version >= v7.6.0) and npm (version >= 4.2.0)
 * [created](https://help.github.com/articles/signing-up-for-a-new-github-account/) a GitHub user account for **@zulipbot** to use
  * invited **@zulipbot**'s user account to
[collaborate](https://help.github.com/articles/inviting-collaborators-to-a-personal-repository/)
on your repository, changing its permission level in the repository to **Admin**. 

### Server
In order to receive events from GitHub, **@zulipbot** must be running on a server. We recommend using [Heroku](https://www.heroku.com/) or [Amazon Web Services (AWS)](https://aws.amazon.com/) for hosting your copy of **@zulipbot**, since both services offer free plans to their consumers. You can choose to host your copy of **@zulipbot** locally, but it is highly discouraged.

Once you have secured a server for **@zulipbot** to operate on, [add a repository webhook](https://developer.github.com/webhooks/creating/) to **@zulipbot**'s server:
 * Enter your server's URL in the **Payload URL** field.
* Set the **Content type** field to `application/json`.
* Set the **Secret** field to a secure token that will be used to validate webhook payloads from GitHub. Read the [GitHub webhook documentation](https://developer.github.com/webhooks/securing/) for more information.
* Select the "Send me **everything**." option in the **Which events would you like to trigger this webhook?** field.

## Installation

1. Open your command line interface (CLI).

2. Download the [latest release](https://github.com/zulip/zulipbot/releases/latest) or clone this repository to your local machine.

  ```sh
  $ git clone https://github.com/zulip/zulipbot.git
  ```

3. Switch to the local copy of this repository.

  ```sh
  $ cd ~/path-to-repo/zulipbot
  ```

4. Install the necessary node packages and dependencies. Any `npm WARN` warnings can be safely ignored.

  ```sh
  $ npm install
  ```

## Configuration
1. Create two files in the `src` folder: one file named `config.js`, the other named `secrets.js`.

  ```sh
  $ touch src/config.js
  $ touch src/secrets.js
  ```

2. Open `/src/config.js` in your preferred text editor.

3. Edit the contents of `src/config.js`, using `src/zulip_project.config.js` as a guide; visit the [Configuration](Configuration) page for more details.

4. Once you are finished modifying `/src/config.js`, run `tools/configLint` to check if your configuration file was set up properly.

  ```sh
  $ tools/configLint
  ```

5. Open `/src/secrets.json` in your preferred text editor.

6. Edit the contents of `src/secrets.js` as follows:
  
  ```json
  module.exports = {
    username: "Username123", // Username123 is the username of @zulipbot's GitHub user account
    password: "Password456" // Password456 is the password of @zulipbot's GitHub user account
  };
  {
    "username": "Username123", // username of @zulipbot's GitHub user account
    "password": "Password456", // password of @zulipbot's GitHub user account
    "webhookSecret": "abc123def456" // secret webhook token (https://developer.github.com/webhooks/securing/)
  }
  ```
  
7. Run the bot to ensure that your environment was configured correctly.

  ```sh
  $ npm start
  ```

***

Congratulations, you have finished the installation of **@zulipbot**! You can now begin using **@zulipbot** to manage your repository.