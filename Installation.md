<div align="center">
<img src="https://raw.githubusercontent.com/zulip/zulipbot/wiki/wiki/installation-header.png" alt="Installation" style="display:block">
<br><br>
</div>

## Getting started
Before you get started, make sure you have [installed](https://git-scm.com/book/en/v2/Getting-Started-Installing-Git) and [configured](https://git-scm.com/book/en/v2/Getting-Started-First-Time-Git-Setup) Git on your local machine.

### Installation

1. Open your command line interface (CLI).

2. Download the [latest release](https://github.com/zulip/zulipbot/releases/latest) or clone this repository to your local machine.

  ```sh
  $ git clone https://github.com/zulip/zulipbot.git
  ```

3. Switch to the local copy of this repository.

  ```sh
  $ cd ~/path-to-repo/zulipbot
  ```

4. Install the necessary node packages and dependencies.

  ```sh
  $ npm install
  ```

### Configuration
4. Create two files in the `src` folder: one file named `config.js`, the other named `secrets.js`.

  ```sh
  $ touch src/config.js
  $ touch src/secrets.js
  ```

5. Run the bot to ensure that your environment was configured correctly.

  ```sh
  $ npm start
  ```

## Collaborate with zulipbot

1. Invite **@zulipbot** to
[collaborate](https://help.github.com/articles/inviting-collaborators-to-a-personal-repository/)
on your organization's repository.
2. Change **@zulipbot**'s permission level in the repository to **Admin**.
3. Finally, add the [**zulipbot** integration](https://github.com/integration/zulipbot)
to your repository.