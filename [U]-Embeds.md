The embed system is pretty simple, you have 2 options to post embeds:
- Embeds via a webhook
- Embeds via a message
***
### Embed Commands:
- !embed create <‎channel‎> <‎urlToEmbedJson‎>
- !embed webhook <‎channel‎> <‎urlToEmbedJson‎> <‎username‎> [avatarUrl]
- !embed edit <‎messageLink‎> <‎urlToEmbedJson‎>
***
### Creating an embed:
- To create an embed you should use the following website: https://leovoel.github.io/embed-visualizer/
  - Any json that is valid on this site should work for the bot
  - The url where the json is stored has to be only the content of the json! (see example below)
    - Wrong: https://pastebin.com/abcdef
    - Correct: https://pastebin.com/raw/abcdef