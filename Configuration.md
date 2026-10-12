# Configuration

The server config is `config/hstg_permissions-server.toml`. You can also change everything in game: open
the History Stages config editor and go to the section **HSTG: Permissions**. Changes apply right away.

| Option | Default | What it does |
|---|---|---|
| `protected_commands` | see [[Protection]] | Commands a stage can take away but never hand out |
| `locked_message` | `LOCKED` | `LOCKED` shows your own message. `VANILLA` answers with Minecraft's "Unknown command", as if the command didn't exist |
| `locked_message_text` | `&cThis command is still locked. &7Needs: &e{stage}` | The message for `LOCKED` |
| `rank_in_chat` | `true` | Show ranks in chat |
| `rank_in_tab_list` | `true` | Show ranks in the tab list |
| `rank_in_name_tag` | `true` | Show ranks on name tags |

## The locked message

Placeholders:

- `{stage}`: the missing stage. If the stage hides its name (History Stages' lock hints are off), it
  shows `???` instead.
- `{command}`: what the player typed.
- `&` starts a colour code, like `&c` for red.

Clear the text to use the translated default, so every player sees it in their own language.
