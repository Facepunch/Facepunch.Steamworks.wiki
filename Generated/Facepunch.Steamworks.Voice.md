# Voice

### Summary
```
No documentation available
```

### Methods
* **[[bool|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]]** [[Decompress|Facepunch.Steamworks.Voice.Decompress]]( **[[byte[]|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]]** input, **[[MemoryStream|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]]** output, **[[uint|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]]** samepleRate )
* **[[bool|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]]** [[Decompress|Facepunch.Steamworks.Voice.Decompress]]( **[[IntPtr|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]]** input, **[[int|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]]** inputoffset, **[[int|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]]** inputsize, **[[MemoryStream|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]]** output, **[[uint|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]]** samepleRate )
* **[[void|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]]** [[Dispose|Facepunch.Steamworks.Voice.Dispose]](  )

### Properties
* **[[DateTime|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]]** [[LastVoiceRecordTime|Facepunch.Steamworks.Voice.LastVoiceRecordTime]]
* **[[uint|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]]** [[OptimalSampleRate|Facepunch.Steamworks.Voice.OptimalSampleRate]]
* **[[TimeSpan|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]]** [[TimeSinceLastVoiceRecord|Facepunch.Steamworks.Voice.TimeSinceLastVoiceRecord]]
* **[[bool|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]]** [[WantsRecording|Facepunch.Steamworks.Voice.WantsRecording]]

### Fields
* **[[Action&lt;IntPtr, int&gt;|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]]** [[OnCompressedData|Facepunch.Steamworks.Voice.OnCompressedData]]
* **[[Action&lt;IntPtr, int&gt;|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]]** [[OnUncompressedData|Facepunch.Steamworks.Voice.OnUncompressedData]]
* **[[bool|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]]** [[IsRecording|Facepunch.Steamworks.Voice.IsRecording]]
* **[[uint|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]]** [[DesiredSampleRate|Facepunch.Steamworks.Voice.DesiredSampleRate]]
