# Server.2
## Constructor
```
Server( uint appId, uint IpAddress, UInt16 GamePort, bool Secure, string VersionString )
```
## Summary
```
Initialize a server - query port will use the same as GamePort (MASTERSERVERUPDATERPORT_USEGAMESOCKETSHARE)
            This means you'll need to detect and manually process and reply to server queries.
```
