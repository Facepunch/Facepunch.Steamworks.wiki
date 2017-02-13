# Voice


### Methods
* public [[bool|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]] **[[Decompress|Facepunch.Steamworks.Voice.Decompress]]**( [[byte[]|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]] input, [[MemoryStream|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]] output, [[uint|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]] samepleRate );
* public [[bool|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]] **[[Decompress|Facepunch.Steamworks.Voice.Decompress]]**( [[IntPtr|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]] input, [[int|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]] inputoffset, [[int|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]] inputsize, [[MemoryStream|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]] output, [[uint|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]] samepleRate );
* public [[void|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]] **[[Dispose|Facepunch.Steamworks.Voice.Dispose]]**(  );
* public [[void|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]] **[[Update|Facepunch.Steamworks.Voice.Update]]**(  );

### Properties
* public [[DateTime|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]] **[[LastVoiceRecordTime|Facepunch.Steamworks.Voice.LastVoiceRecordTime]]** { get; set; }
* public [[uint|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]] **[[OptimalSampleRate|Facepunch.Steamworks.Voice.OptimalSampleRate]]** { get; set; }
* public [[TimeSpan|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]] **[[TimeSinceLastVoiceRecord|Facepunch.Steamworks.Voice.TimeSinceLastVoiceRecord]]** { get; set; }
* public [[bool|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]] **[[WantsRecording|Facepunch.Steamworks.Voice.WantsRecording]]** { get; set; }

### Fields
* public [[Action&lt;IntPtr, int&gt;|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]] **[[OnCompressedData|Facepunch.Steamworks.Voice.OnCompressedData]]**;
* public [[Action&lt;IntPtr, int&gt;|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]] **[[OnUncompressedData|Facepunch.Steamworks.Voice.OnUncompressedData]]**;
* public [[bool|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]] **[[IsRecording|Facepunch.Steamworks.Voice.IsRecording]]**;
* public [[uint|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]] **[[DesiredSampleRate|Facepunch.Steamworks.Voice.DesiredSampleRate]]**;
