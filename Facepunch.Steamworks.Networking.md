# Networking

### Summary
```
No documentation available
```

### Methods
* **void** [[Dispose|Facepunch.Steamworks.Networking.Dispose]](  )
* **bool** [[SendP2PPacket|Facepunch.Steamworks.Networking.SendP2PPacket]]( **ulong** steamid, **byte[]** data, **int** length, **SendType** eP2PSendType, **int** nChannel )
* **void** [[SetListenChannel|Facepunch.Steamworks.Networking.SetListenChannel]]( **int** ChannelId, **bool** Listen )

### Properties

### Fields
* **Action\<ulong, MemoryStream, int\>** [[OnP2PData|Facepunch.Steamworks.Networking.OnP2PData]]
* **Func\<ulong, bool\>** [[OnIncomingConnection|Facepunch.Steamworks.Networking.OnIncomingConnection]]
* **Action\<ulong, SessionError\>** [[OnConnectionFailed|Facepunch.Steamworks.Networking.OnConnectionFailed]]
