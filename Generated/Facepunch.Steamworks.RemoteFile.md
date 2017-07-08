# RemoteFile

### Summary
Represents a file stored in a user's Steam Cloud.



### Methods
* public [[bool|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]] **[[Delete|Facepunch.Steamworks.RemoteFile.Delete]]**(  );
* public [[bool|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]] **[[Download|Facepunch.Steamworks.RemoteFile.Download]]**( [[DownloadCallback|Facepunch.Steamworks.RemoteFile.DownloadCallback]] onSuccess, [[FailureCallback|Facepunch.Steamworks.Callbacks.FailureCallback]] onFailure );
* public [[bool|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]] **[[GetDownloadProgress|Facepunch.Steamworks.RemoteFile.GetDownloadProgress]]**( [[Int32&|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]] bytesDownloaded, [[Int32&|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]] bytesExpected );
* public [[Stream|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]] **[[OpenRead|Facepunch.Steamworks.RemoteFile.OpenRead]]**(  );
* public [[RemoteFileWriteStream|Facepunch.Steamworks.RemoteFileWriteStream]] **[[OpenWrite|Facepunch.Steamworks.RemoteFile.OpenWrite]]**(  );
* public [[byte[]|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]] **[[ReadAllBytes|Facepunch.Steamworks.RemoteFile.ReadAllBytes]]**(  );
* public [[string|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]] **[[ReadAllText|Facepunch.Steamworks.RemoteFile.ReadAllText]]**( [[Encoding|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]] encoding );
* public [[bool|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]] **[[Share|Facepunch.Steamworks.RemoteFile.Share]]**( [[ShareCallback|Facepunch.Steamworks.RemoteFile.ShareCallback]] onSuccess, [[FailureCallback|Facepunch.Steamworks.Callbacks.FailureCallback]] onFailure );
* public [[void|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]] **[[WriteAllBytes|Facepunch.Steamworks.RemoteFile.WriteAllBytes]]**( [[byte[]|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]] buffer );
* public [[void|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]] **[[WriteAllText|Facepunch.Steamworks.RemoteFile.WriteAllText]]**( [[string|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]] text, [[Encoding|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]] encoding );

### Properties
* public [[bool|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]] **[[Exists|Facepunch.Steamworks.RemoteFile.Exists]]** { get; set; }
* public [[string|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]] **[[FileName|Facepunch.Steamworks.RemoteFile.FileName]]** { get; set; }
* public [[bool|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]] **[[IsDownloaded|Facepunch.Steamworks.RemoteFile.IsDownloaded]]** { get; set; }
* public [[bool|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]] **[[IsDownloading|Facepunch.Steamworks.RemoteFile.IsDownloading]]** { get; set; }
* public [[bool|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]] **[[IsShared|Facepunch.Steamworks.RemoteFile.IsShared]]** { get; set; }
* public [[ulong|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]] **[[OwnerId|Facepunch.Steamworks.RemoteFile.OwnerId]]** { get; set; }
* public [[ulong|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]] **[[SharingId|Facepunch.Steamworks.RemoteFile.SharingId]]** { get; set; }
* public [[int|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]] **[[SizeInBytes|Facepunch.Steamworks.RemoteFile.SizeInBytes]]** { get; set; }
