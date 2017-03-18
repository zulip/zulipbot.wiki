<div align="center">
<img src="https://raw.githubusercontent.com/zulip/zulipbot/wiki/wiki/commands-header.png" alt="Commands" style="display:block">
<br><br>
</div>

This is a list of the current **commands** that **zulipbot** supports. 
* Only **one** command can be used per comment/body.
* Comments edited to be included in a comment/body will **not** work.
* Commands within code blocks will be **ignored** and any commands that follow in the same comment/body will **not** work.

## Format

### `@username command "multiple" "arguments"` 
* `username` — The `username` object configured in `src/secrets.js`; the username that **zulipbot** is authenticated as.
* `command` — The specified command that will trigger a response or action from **zulipbot**.
* `"multiple" "arguments"` — The arguments for commands are surrounded with double quotes (`"`); only certain commands **require** arguments.

## Commands

### `@username claim`

Assigns the commenter to an issue (or issue creator if included in an issue body). Works in **issue comments** and **opened issue bodies**.

  * If `inProgressLabel` is defined in `src/config.js`, a label with the value of `inProgressLabel` will be added to the claimed issue.

### `@username abandon`/`@username unclaim`

Unassigns the commenter from an issue. Works in **issue/pull request comments**.

  * If `inProgressLabel` is defined in `src/config.js` and is labeled on the abandoned issue/pull request, a label with the value of `inProgressLabel` will be removed from the issue/pull request.

