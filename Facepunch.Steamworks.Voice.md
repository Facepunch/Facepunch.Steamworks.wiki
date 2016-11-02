# Voice

## Methods
##### `bool` [[Decompress|Facepunch.Steamworks.Voice.Decompress]]( `Byte[]` **input**, `MemoryStream` **output**, `UInt32` **samepleRate** )
*No documentation available*

##### `bool` [[Decompress|Facepunch.Steamworks.Voice.Decompress]]( `IntPtr` **input**, `int` **inputoffset**, `int` **inputsize**, `MemoryStream` **output**, `UInt32` **samepleRate** )
*No documentation available*

##### `void` [[Dispose|Facepunch.Steamworks.Voice.Dispose]](  )
*No documentation available*


##### Properties
### `DateTime` [[LastVoiceRecordTime|Facepunch.Steamworks.Voice.LastVoiceRecordTime]]
The last time voice was detected, recorded

### `UInt32` [[OptimalSampleRate|Facepunch.Steamworks.Voice.OptimalSampleRate]]
Returns the optimal sample rate for voice - according to Steam

### `TimeSpan` [[TimeSinceLastVoiceRecord|Facepunch.Steamworks.Voice.TimeSinceLastVoiceRecord]]
*No documentation available*

### `bool` [[WantsRecording|Facepunch.Steamworks.Voice.WantsRecording]]
If set to true we are listening to the mic. 
            You should usually toggle this with the press of a key for push to talk.


## Fields
### OnCompressedData
### OnUncompressedData
### IsRecording
### DesiredSampleRate
