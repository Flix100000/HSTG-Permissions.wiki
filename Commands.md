# Commands

`/hstgperms` needs operator level 2. It belongs to this addon, so a stage can hand it to non-operators
but never take it away.

## /hstgperms check

```
/hstgperms check <player> <command…>
```

Runs nothing. It tells you whether the player may use the command and why. Write the command without the
slash, with its arguments: `/hstgperms check Steve gamemode creative`.

The answer is one of these:

- The player may use it. You also see which stage gives it and which entry matched.
- The player may not use it, and you see which stages are missing.
- No stage decides, so Minecraft does. The answer says whether Minecraft allows it.
- The command doesn't exist on this server.

If the command is on the protected list or belongs to History Stages or this addon, there's an extra
note about that.

## /hstgperms verbose

```
/hstgperms verbose on [player]
/hstgperms verbose off
```

While it's on, you get one chat line for every command a player runs: who ran it, what, and the same
answer `check` would give. Without a player you see everyone; with a player only them. Tab completion is
not logged.

The same lines go to the server log while at least one person is watching. The console can turn it on
too, then it only goes to the log.

Verbose lives in memory only. It stops when you log out or the server restarts.
