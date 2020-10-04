# Getting an API key
+ To get an api key simply use the following command on your discord server and you will receive one via private chat (this works only for the host role currently, for the url simply check the bots response) (this currently works only for the host): !createapiuser
+ All endpoints require you to use an API key, you can either include the key in the querystring or in the header, in both cases its name is: ApiKey

+ ### You can share this key with trustworthy people, if it happens to get public or you need to revoke/change it, contact ??????#0284 Incase of abuse or willingly sharing it in public, you might get blacklisted from the API (permanently) (trying to bypass this will result in a complete ban from using the bot!)

+ Currently there is no rate limit implemented but this is something I will later probably implement (don't worry though, i will allow high limits)

***
# Endpoints (baseurl/api, example: http://www.google.com/api)
### Verification: /verification
+ /getuser/single/{type}/{id}
  * [Required] type: which id type to use (discordid or osuid)
  * [Required] id: id of the user  
+ /getuser/list/{limit}/{start}
  * [Optional] limit: how many users to get (default: 100, max: 100)
  * [Optional] start: at which index to start (default: 0)  

+ Returns:

| Type | Key | Description |
|---|---|---|
| long | Id | Id of db entry |
| long | DiscordUserId | Discord id of user |
| long | OsuUserId | osu! id of user |


### Session Stats: /session
+ User Profile
  * /getprofile/{discordGuildId}/{osuUserId}
    * [Required] discordGuildId: Discord Server Id
    * [Required] osuUserId: Osu id of user

+ Team Profile
  * /getteamprofile/{discordGuildId}/{teamName}
    * [Required] discordGuildId: Discord Server Id
    * [Required] teamName: Team name

+ Raw Result
  * /getresultraw/{discordGuildId}/{matchId}
    * [Required] discordGuildId: Discord Server Id
    * [Required] matchId: Osu id of match

  * 

+ User Profile Returns:

| Type |Key |Description |
|---|---|---|
| long | OsuUserId |
| string | Username |
| string | Teamname |
| double | AverageAccuracy |
| double | AverageScore |
| double | AverageMisses |
| double | AverageCombo |
| double | AveragePerformance | GPS, Calculated by custom formula |
| double | OverallRating | OR, Calculated by custom formula |
| int | MatchMvps | Calculated by custom formula |
| DateTime | LastUpdated | Example: 5/1/2008 6:32:06 PM |

+ Team Profile Returns:

| Type |Key |Description |
|---|---|---|
| string | TeamName |
| string | MVPName | Calculated by custom formula |
| int | TotalMatchMVPs | Calculated by custom formula |
| double | OverallRating | OR, Calculated by custom formula |
| double | AverageGeneralPerformanceScore | GPS, Calculated by custom formula |
| double | AverageAccuracy |
| double | AverageScore |
| double | AverageMisses |
| double | AverageCombo |
| double | TeamRating | Calculated by custom formula |
| DateTime | LastUpdated | Example: 5/1/2008 6:32:06 PM |

+ Raw Result Returns:
  * documentation for endpoint data TBD

| Type |Key |Description |
|---|---|---|

### Global Stats: /globalstats
+ User Profile
  * /getprofile/{osuId}
    * [Required] osuId: osu id of user

+ Returns:

| Type |Key |Description |
|---|---|---|
| string | Username |
| long | OsuId |
| double | BWSRank |
| int | TournamentWins |
| string | LastPlacement |
| int | TournamentsPlayed |
| int | BadgeCount |
| DateTime | LastUpdated | Example: 5/1/2008 6:32:06 PM |


### Default API response otherwise:

| Type |Key |Description |
|---|---|---|
| string | Code | HTTPStatusCode, example: 400 - BadRequest
| string | Message |