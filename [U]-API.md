# Getting an API key
+ To get an api key simply use the following command on your discord server and you will receive one via private chat (this works only for the host role currently, for the url simply check the bots response) (this currently works only for the host): !createapiuser
+ All endpoints require you to use an API key, you can either include the key in the querystring or in the header, in both cases its name is: apikey

+ ### You can share this key with trustworthy people, if it happens to get public or you need to revoke/change it, contact ??????#0284 Incase of abuse or willingly sharing it in public, you might get blacklisted from the API (permanently) (trying to bypass this will result in a complete ban from using the bot!)

+ Currently there is no rate limit implemented but this is something I will later probably implement (don't worry though, i will allow high limits)

***
# Endpoints
+ /verification/getuser
  - <‎id: ulong/long (discord: ulong, osu: long, default: ulong)‎>
  - <‎type: string (discordid/osuid, default: discordId)‎>

+ /verification/listusers
  - [start long (default: 0)]
  - [limit int (max 100, default: 100)]

+ Example Output:
```json
[
  {
    "Id": 0,
    "DiscordUserId": 1234,
    "OsuUserId": 1234
  },
  {
    "Id": 1,
    "DiscordUserId": 5678,
    "OsuUserId": 5678
  },
  {
    "Id": 2,
    "DiscordUserId": 9000,
    "OsuUserId": 9000
  }
]
```