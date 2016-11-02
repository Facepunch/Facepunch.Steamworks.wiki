# Voice

### Methods
* `bool` [[Decompress|Facepunch.Steamworks.Voice.Decompress]]( `Byte[]` **input**, `MemoryStream` **output**, `UInt32` **samepleRate** )
* `bool` [[Decompress|Facepunch.Steamworks.Voice.Decompress]]( `IntPtr` **input**, `int` **inputoffset**, `int` **inputsize**, `MemoryStream` **output**, `UInt32` **samepleRate** )
* `void` [[Dispose|Facepunch.Steamworks.Voice.Dispose]](  )

### Properties
* `DateTime` [[LastVoiceRecordTime|Facepunch.Steamworks.Voice.LastVoiceRecordTime]]

* `UInt32` [[OptimalSampleRate|Facepunch.Steamworks.Voice.OptimalSampleRate]]

* `TimeSpan` [[TimeSinceLastVoiceRecord|Facepunch.Steamworks.Voice.TimeSinceLastVoiceRecord]]

* `bool` [[WantsRecording|Facepunch.Steamworks.Voice.WantsRecording]]


### Fields
* `Action\<IntPtr, int\>` [[OnCompressedData|Facepunch.Steamworks.Voice.OnCompressedData]]
* `Action\<IntPtr, int\>` [[OnUncompressedData|Facepunch.Steamworks.Voice.OnUncompressedData]]
* `bool` [[IsRecording|Facepunch.Steamworks.Voice.IsRecording]]
* `UInt32` [[DesiredSampleRate|Facepunch.Steamworks.Voice.DesiredSampleRate]]
