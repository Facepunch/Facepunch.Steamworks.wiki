# Server.3
## Constructor
[[Server|Facepunch.Steamworks.Server.Server.3]]( **[[uint|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]]** appId, **[[uint|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]]** IpAddress, **[[UInt16|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]]** GamePort, **[[bool|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]]** Secure, **[[string|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]]** VersionString )

## Summary
Initialize a server - query port will use the same as GamePort (MASTERSERVERUPDATERPORT_USEGAMESOCKETSHARE)
This means you'll need to detect and manually process and reply to server queries.
