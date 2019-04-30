## Can I use Client and Server in the same app?

Yes that shouldn't be a problem.


## Do I need a steam_appid.txt file?

Not anymore. We set environmental vars instead (SteamAppId and SteamGameId). This is done automatically for you so you don't have to worry about it. Just pass your AppId to SteamClient.Init and it will work.