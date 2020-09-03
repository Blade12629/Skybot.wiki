| Key  | Type  | Default  | Description  | Example | ReadOnly |
|---|:---:|:---:|---|:---:|:---:|
|ID | long | 0 | Id of db row  |---|true|
|GuildId   | long  | 0 | Id of discord server  |---|true|
|AnalyzeChannelId | long | 0 | Channel which should by used for match analysis |---|---|
|AnalyzeWarmupMatches | short | 0 | Count of warmup matches per match |---|---|
|VerifiedNameAutoSet | bool | false | Set if auto-rename should be enabled | |---|
|VerifiedRoleId | long | 0 | Set the verified role which the user should receive|---|---|
|WelcomeMessage | string | null | Set the current welcome message (supports {mention})| Welcome {mention}!|---|
|WelcomeChannel | long | 0 | Set the current welcome channel id (required for welcome message)|---|---|
|TicketDiscordChannelId | long | 0 | Set the channel where the bot should submitt tickets |---|---|
|CommandChannelId | long | 0 | Restrict commands from users to a specific channel |---|---|
|MutedRoleId | long | 0 | Set the muted role id |---|---|
|Prefix | char | ! | Set the command prefix |---|---|
|Debug | bool | false | Set if debug mode should be enabled (more details on unhandled command errors) |true/false |---|
|DebugChannel | long | 0 | Id of the debug channel (requires Debug enabled for command errors, but works Debug disabled for the banned message) (displays debug logs)|---|---|
|BlacklistRoleId | long | 0 | Id of the blacklist role |---|---|

# Using the config
|Command |Description |
|---|---|
|!config list |Lists all config Keys |
|!config set <‎key‎> <‎value‎> |Sets a specific key (key is case-sensitive) |
|!config get <‎key‎> |Displays the current value for that key (key is case-sensitive)|