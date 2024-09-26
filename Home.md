## Administration
After adjusting your configuration and starting up your server, you would want to make a hub level so players can join into a game session or view previous games. Prepare two portal areas which separates the two "play" and "view" modes then use the `/addzone` command to create a zone which triggers a command when a player moves into that area.

The `/addzone` command expects two coordinate pairs and a command. For example, to create a 3x3x3 "play" zone on a corner of the level, you would issue `/addzone 0 0 0 2 2 2 /play`. Recommended commands to put into zones of a hub level are `/play` and `/view`.
## VCR
While building, you can invoke the VCR to check through a level's history. This can be useful to undo mistakes or to check how a level looked at one point. Before any of its related commands can be used, the level must be put into VCR mode which is done by using `/vcr` which will also disable edits until the mode is aborted or a state is committed.

`/rewind 1` - undos actions. (Alias: `/undo`)

`/fastforward 1` - redos rewinded actions. (Alias: `/redo`)

`/commit` - loads current state seen in the VCR preview. Will override change record.

Using `/abort` aborts VCR preview, loading state as it was before enabling VCR.