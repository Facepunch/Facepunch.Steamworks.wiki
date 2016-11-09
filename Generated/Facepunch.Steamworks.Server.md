# Server

### Summary
```
Initialize this class for Game Servers.
Game servers offer a limited amount of Steam functionality - and don't require the Steam client.
```

### Constructors
* [[Server|Facepunch.Steamworks.Server.Server.1]]( **uint** appId, **uint** IpAddress, **UInt16** SteamPort, **UInt16** GamePort, **UInt16** QueryPort, **bool** Secure, **string** VersionString )
* [[Server|Facepunch.Steamworks.Server.Server.2]]( **uint** appId, **uint** IpAddress, **UInt16** GamePort, **UInt16** QueryPort, **bool** Secure, **string** VersionString )
* [[Server|Facepunch.Steamworks.Server.Server.3]]( **uint** appId, **uint** IpAddress, **UInt16** GamePort, **bool** Secure, **string** VersionString )

### Methods
* **void** [[Dispose|Facepunch.Steamworks.Server.Dispose]](  )
* **void** [[LogOnAnonymous|Facepunch.Steamworks.Server.LogOnAnonymous]](  )
* **void** [[SetKey|Facepunch.Steamworks.Server.SetKey]]( **string** Key, **string** Value )
* **void** [[Update|Facepunch.Steamworks.Server.Update]](  )
* **void** [[UpdatePlayer|Facepunch.Steamworks.Server.UpdatePlayer]]( **ulong** steamid, **string** name, **int** score )

### Properties
* **uint** [[AppId|Facepunch.Steamworks.Server.AppId]]
* **ServerAuth** [[Auth|Facepunch.Steamworks.Server.Auth]]
* **int** [[BotCount|Facepunch.Steamworks.Server.BotCount]]
* **string** [[GameDescription|Facepunch.Steamworks.Server.GameDescription]]
* **string** [[GameTags|Facepunch.Steamworks.Server.GameTags]]
* **Inventory** [[Inventory|Facepunch.Steamworks.Server.Inventory]]
* **bool** [[IsValid|Facepunch.Steamworks.Server.IsValid]]
* **bool** [[LoggedOn|Facepunch.Steamworks.Server.LoggedOn]]
* **string** [[MapName|Facepunch.Steamworks.Server.MapName]]
* **int** [[MaxPlayers|Facepunch.Steamworks.Server.MaxPlayers]]
* **string** [[ModDir|Facepunch.Steamworks.Server.ModDir]]
* **Networking** [[Networking|Facepunch.Steamworks.Server.Networking]]
* **bool** [[Passworded|Facepunch.Steamworks.Server.Passworded]]
* **string** [[Product|Facepunch.Steamworks.Server.Product]]
* **IPAddress** [[PublicIp|Facepunch.Steamworks.Server.PublicIp]]
* **ServerQuery** [[Query|Facepunch.Steamworks.Server.Query]]
* **string** [[ServerName|Facepunch.Steamworks.Server.ServerName]]
* **ServerStats** [[Stats|Facepunch.Steamworks.Server.Stats]]
* **Workshop** [[Workshop|Facepunch.Steamworks.Server.Workshop]]

### Fields
