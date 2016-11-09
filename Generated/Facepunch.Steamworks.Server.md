# Server

### Summary
```
Initialize this class for Game Servers.
Game servers offer a limited amount of Steam functionality - and don't require the Steam client.
```

### Constructors
* [[Server|Facepunch.Steamworks.Server.Server.1]]( **[[uint|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]]** appId, **[[uint|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]]** IpAddress, **[[UInt16|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]]** SteamPort, **[[UInt16|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]]** GamePort, **[[UInt16|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]]** QueryPort, **[[bool|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]]** Secure, **[[string|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]]** VersionString )
* [[Server|Facepunch.Steamworks.Server.Server.2]]( **[[uint|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]]** appId, **[[uint|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]]** IpAddress, **[[UInt16|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]]** GamePort, **[[UInt16|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]]** QueryPort, **[[bool|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]]** Secure, **[[string|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]]** VersionString )
* [[Server|Facepunch.Steamworks.Server.Server.3]]( **[[uint|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]]** appId, **[[uint|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]]** IpAddress, **[[UInt16|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]]** GamePort, **[[bool|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]]** Secure, **[[string|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]]** VersionString )

### Methods
* **[[void|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]]** [[Dispose|Facepunch.Steamworks.Server.Dispose]](  )
* **[[void|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]]** [[LogOnAnonymous|Facepunch.Steamworks.Server.LogOnAnonymous]](  )
* **[[void|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]]** [[SetKey|Facepunch.Steamworks.Server.SetKey]]( **[[string|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]]** Key, **[[string|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]]** Value )
* **[[void|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]]** [[Update|Facepunch.Steamworks.Server.Update]](  )
* **[[void|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]]** [[UpdatePlayer|Facepunch.Steamworks.Server.UpdatePlayer]]( **[[ulong|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]]** steamid, **[[string|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]]** name, **[[int|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]]** score )

### Properties
* **[[uint|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]]** [[AppId|Facepunch.Steamworks.Server.AppId]]
* **[[ServerAuth|Facepunch.Steamworks.ServerAuth]]** [[Auth|Facepunch.Steamworks.Server.Auth]]
* **[[int|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]]** [[BotCount|Facepunch.Steamworks.Server.BotCount]]
* **[[string|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]]** [[GameDescription|Facepunch.Steamworks.Server.GameDescription]]
* **[[string|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]]** [[GameTags|Facepunch.Steamworks.Server.GameTags]]
* **[[Inventory|Facepunch.Steamworks.Inventory]]** [[Inventory|Facepunch.Steamworks.Server.Inventory]]
* **[[bool|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]]** [[IsValid|Facepunch.Steamworks.Server.IsValid]]
* **[[bool|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]]** [[LoggedOn|Facepunch.Steamworks.Server.LoggedOn]]
* **[[string|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]]** [[MapName|Facepunch.Steamworks.Server.MapName]]
* **[[int|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]]** [[MaxPlayers|Facepunch.Steamworks.Server.MaxPlayers]]
* **[[string|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]]** [[ModDir|Facepunch.Steamworks.Server.ModDir]]
* **[[Networking|Facepunch.Steamworks.Networking]]** [[Networking|Facepunch.Steamworks.Server.Networking]]
* **[[bool|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]]** [[Passworded|Facepunch.Steamworks.Server.Passworded]]
* **[[string|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]]** [[Product|Facepunch.Steamworks.Server.Product]]
* **[[IPAddress|System.Net.IPAddress]]** [[PublicIp|Facepunch.Steamworks.Server.PublicIp]]
* **[[ServerQuery|Facepunch.Steamworks.ServerQuery]]** [[Query|Facepunch.Steamworks.Server.Query]]
* **[[string|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]]** [[ServerName|Facepunch.Steamworks.Server.ServerName]]
* **[[ServerStats|Facepunch.Steamworks.ServerStats]]** [[Stats|Facepunch.Steamworks.Server.Stats]]
* **[[Workshop|Facepunch.Steamworks.Workshop]]** [[Workshop|Facepunch.Steamworks.Server.Workshop]]
