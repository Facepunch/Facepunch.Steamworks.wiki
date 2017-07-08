# RemoteStorage

### Summary
Handles Steam Cloud related actions.



### Methods
* public [[RemoteFile|Facepunch.Steamworks.RemoteFile]] **[[CreateFile|Facepunch.Steamworks.RemoteStorage.CreateFile]]**( [[string|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]] path );
* public [[void|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]] **[[Dispose|Facepunch.Steamworks.RemoteStorage.Dispose]]**(  );
* public [[bool|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]] **[[FileExists|Facepunch.Steamworks.RemoteStorage.FileExists]]**( [[string|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]] path );
* public [[RemoteFile|Facepunch.Steamworks.RemoteFile]] **[[OpenFile|Facepunch.Steamworks.RemoteStorage.OpenFile]]**( [[string|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]] path );
* public [[RemoteFile|Facepunch.Steamworks.RemoteFile]] **[[OpenSharedFile|Facepunch.Steamworks.RemoteStorage.OpenSharedFile]]**( [[ulong|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]] sharingId );
* public [[byte[]|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]] **[[ReadBytes|Facepunch.Steamworks.RemoteStorage.ReadBytes]]**( [[string|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]] path );
* public [[string|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]] **[[ReadString|Facepunch.Steamworks.RemoteStorage.ReadString]]**( [[string|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]] path, [[Encoding|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]] encoding );
* public [[bool|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]] **[[WriteBytes|Facepunch.Steamworks.RemoteStorage.WriteBytes]]**( [[string|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]] path, [[byte[]|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]] data );
* public [[bool|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]] **[[WriteString|Facepunch.Steamworks.RemoteStorage.WriteString]]**( [[string|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]] path, [[string|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]] text, [[Encoding|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]] encoding );

### Properties
* public [[int|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]] **[[FileCount|Facepunch.Steamworks.RemoteStorage.FileCount]]** { get; set; }
* public [[IEnumerable&lt;RemoteFile&gt;|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]] **[[Files|Facepunch.Steamworks.RemoteStorage.Files]]** { get; set; }
* public [[bool|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]] **[[IsCloudEnabledForAccount|Facepunch.Steamworks.RemoteStorage.IsCloudEnabledForAccount]]** { get; set; }
* public [[bool|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]] **[[IsCloudEnabledForApp|Facepunch.Steamworks.RemoteStorage.IsCloudEnabledForApp]]** { get; set; }
* public [[ulong|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]] **[[QuotaRemaining|Facepunch.Steamworks.RemoteStorage.QuotaRemaining]]** { get; set; }
* public [[ulong|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]] **[[QuotaTotal|Facepunch.Steamworks.RemoteStorage.QuotaTotal]]** { get; set; }
* public [[ulong|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]] **[[QuotaUsed|Facepunch.Steamworks.RemoteStorage.QuotaUsed]]** { get; set; }
