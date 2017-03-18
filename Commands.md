<div align="center">
<img src="https://raw.githubusercontent.com/zulip/zulipbot/wiki/wiki/commands-header.png" alt="Commands" style="display:block">
<br><br>
</div>

This is a list of the current **commands** that **zulipbot** supports. Only **one** command can be used per comment/body. Commands within code blocks will be **ignored** and any commands that follow in the same comment/body will **not** work.

## Format

### `@username command "multiple" "arguments"` 
* `username` — The `username` object configured in `src/secrets.js`; the username that **zulipbot** is authenticated as.
* `command` — The specified command that will trigger a response or action from **zulipbot**.
* `"multiple" "arguments"` — The arguments for commands are surrounded with double quotes (`"`); only certain commands **require** arguments.