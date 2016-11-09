# Server

### Summary
Initialize this class for Game Servers.

Game servers offer a limited amount of Steam functionality - and don't require the Steam client.



### Constructors
* public **[[Server|Facepunch.Steamworks.Server.Server.1]]**( [[uint|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]] appId, [[uint|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]] IpAddress, [[UInt16|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]] SteamPort, [[UInt16|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]] GamePort, [[UInt16|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]] QueryPort, [[bool|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]] Secure, [[string|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]] VersionString );
* public **[[Server|Facepunch.Steamworks.Server.Server.2]]**( [[uint|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]] appId, [[uint|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]] IpAddress, [[UInt16|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]] GamePort, [[UInt16|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]] QueryPort, [[bool|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]] Secure, [[string|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]] VersionString );
* public **[[Server|Facepunch.Steamworks.Server.Server.3]]**( [[uint|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]] appId, [[uint|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]] IpAddress, [[UInt16|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]] GamePort, [[bool|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]] Secure, [[string|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]] VersionString );

### Methods
* public [[void|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]] **[[Dispose|Facepunch.Steamworks.Server.Dispose]]**(  );
* public [[void|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]] **[[LogOnAnonymous|Facepunch.Steamworks.Server.LogOnAnonymous]]**(  );
* public [[void|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]] **[[SetKey|Facepunch.Steamworks.Server.SetKey]]**( [[string|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]] Key, [[string|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]] Value );
* public [[void|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]] **[[Update|Facepunch.Steamworks.Server.Update]]**(  );
* public [[void|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]] **[[UpdatePlayer|Facepunch.Steamworks.Server.UpdatePlayer]]**( [[ulong|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]] steamid, [[string|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]] name, [[int|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]] score );

### Properties
* public [[uint|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]] **[[AppId|Facepunch.Steamworks.Server.AppId]]** { get; set; }
* public [[ServerAuth|Facepunch.Steamworks.ServerAuth]] **[[Auth|Facepunch.Steamworks.Server.Auth]]** { get; set; }
* public [[int|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]] **[[BotCount|Facepunch.Steamworks.Server.BotCount]]** { get; set; }
* public [[string|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]] **[[GameDescription|Facepunch.Steamworks.Server.GameDescription]]** { get; set; }
* public [[string|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]] **[[GameTags|Facepunch.Steamworks.Server.GameTags]]** { get; set; }
* public [[Inventory|Facepunch.Steamworks.Inventory]] **[[Inventory|Facepunch.Steamworks.Server.Inventory]]** { get; set; }
* public [[bool|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]] **[[IsValid|Facepunch.Steamworks.Server.IsValid]]** { get; set; }
* public [[bool|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]] **[[LoggedOn|Facepunch.Steamworks.Server.LoggedOn]]** { get; set; }
* public [[string|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]] **[[MapName|Facepunch.Steamworks.Server.MapName]]** { get; set; }
* public [[int|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]] **[[MaxPlayers|Facepunch.Steamworks.Server.MaxPlayers]]** { get; set; }
* public [[string|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]] **[[ModDir|Facepunch.Steamworks.Server.ModDir]]** { get; set; }
* public [[Networking|Facepunch.Steamworks.Networking]] **[[Networking|Facepunch.Steamworks.Server.Networking]]** { get; set; }
* public [[bool|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]] **[[Passworded|Facepunch.Steamworks.Server.Passworded]]** { get; set; }
* public [[string|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]] **[[Product|Facepunch.Steamworks.Server.Product]]** { get; set; }
* public [[IPAddress|System.Net.IPAddress]] **[[PublicIp|Facepunch.Steamworks.Server.PublicIp]]** { get; set; }
* public [[ServerQuery|Facepunch.Steamworks.ServerQuery]] **[[Query|Facepunch.Steamworks.Server.Query]]** { get; set; }
* public [[string|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]] **[[ServerName|Facepunch.Steamworks.Server.ServerName]]** { get; set; }
* public [[ServerStats|Facepunch.Steamworks.ServerStats]] **[[Stats|Facepunch.Steamworks.Server.Stats]]** { get; set; }
* public [[Workshop|Facepunch.Steamworks.Workshop]] **[[Workshop|Facepunch.Steamworks.Server.Workshop]]** { get; set; }
