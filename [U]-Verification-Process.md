# 1. Verification
### To be verified with the bot, simply do as follow:
1.  Use `!verify` commands (either in the server or by DM the bot) 
1.  The bot will send the user a message, prompting to send a DM to Skyfly in osu! with a specific commands (e.g `!verify <code>`)
1.  After successfully verified, the user should receive a confirmation from the bot.

Keep in mind, user has to enable `Allow direct messages from server member` in order to do this process.

### In case user is already verified in another server, where Skybot is also in: 
- The bot should automatically sync that user with the server.
- If not, user or mod/admin/host can do as follow:
    - User: Use command `!sync` to synchronize the verification between server. If successful, the verified role should appear.
    - Mod/Admin: Able to force sync an user using `!sync <mention/discordUserID>` (e.g `!sync 123456789123456` or `!sync @user#0001`).
    - Host: Force synchronize all users on your server `!sync @@all`

### NOTE:
- Any discord account/osu account can only be linked once, if you require multiple discord accounts to be linked to the same osu account, contact us on discord