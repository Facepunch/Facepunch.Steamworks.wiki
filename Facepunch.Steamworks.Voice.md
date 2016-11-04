# Voice

### Summary
```
No documentation available
```

### Constructors
* [[Voice|Facepunch.Steamworks.Voice.Voice.1]]( **Client** client )

### Methods
* **bool** [[Decompress|Facepunch.Steamworks.Voice.Decompress]]( **byte[]** input, **MemoryStream** output, **uint** samepleRate )
* **bool** [[Decompress|Facepunch.Steamworks.Voice.Decompress]]( **IntPtr** input, **int** inputoffset, **int** inputsize, **MemoryStream** output, **uint** samepleRate )
* **void** [[Dispose|Facepunch.Steamworks.Voice.Dispose]](  )

### Properties
* **DateTime** [[LastVoiceRecordTime|Facepunch.Steamworks.Voice.LastVoiceRecordTime]]
* **uint** [[OptimalSampleRate|Facepunch.Steamworks.Voice.OptimalSampleRate]]
* **TimeSpan** [[TimeSinceLastVoiceRecord|Facepunch.Steamworks.Voice.TimeSinceLastVoiceRecord]]
* **bool** [[WantsRecording|Facepunch.Steamworks.Voice.WantsRecording]]

### Fields
* **Action\<IntPtr, int\>** [[OnCompressedData|Facepunch.Steamworks.Voice.OnCompressedData]]
* **Action\<IntPtr, int\>** [[OnUncompressedData|Facepunch.Steamworks.Voice.OnUncompressedData]]
* **bool** [[IsRecording|Facepunch.Steamworks.Voice.IsRecording]]
* **uint** [[DesiredSampleRate|Facepunch.Steamworks.Voice.DesiredSampleRate]]
