# RemoteFileWriteStream

### Summary
Stream used to write to a .



### Methods
* public [[void|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]] **[[Cancel|Facepunch.Steamworks.RemoteFileWriteStream.Cancel]]**(  );
* public [[void|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]] **[[Close|Facepunch.Steamworks.RemoteFileWriteStream.Close]]**(  );
* public [[void|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]] **[[Flush|Facepunch.Steamworks.RemoteFileWriteStream.Flush]]**(  );
* public [[int|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]] **[[Read|Facepunch.Steamworks.RemoteFileWriteStream.Read]]**( [[byte[]|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]] buffer, [[int|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]] offset, [[int|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]] count );
* public [[Int64|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]] **[[Seek|Facepunch.Steamworks.RemoteFileWriteStream.Seek]]**( [[Int64|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]] offset, [[SeekOrigin|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]] origin );
* public [[void|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]] **[[SetLength|Facepunch.Steamworks.RemoteFileWriteStream.SetLength]]**( [[Int64|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]] value );
* public [[void|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]] **[[Write|Facepunch.Steamworks.RemoteFileWriteStream.Write]]**( [[byte[]|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]] buffer, [[int|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]] offset, [[int|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]] count );

### Properties
* public [[bool|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]] **[[CanRead|Facepunch.Steamworks.RemoteFileWriteStream.CanRead]]** { get; set; }
* public [[bool|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]] **[[CanSeek|Facepunch.Steamworks.RemoteFileWriteStream.CanSeek]]** { get; set; }
* public [[bool|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]] **[[CanTimeout|Facepunch.Steamworks.RemoteFileWriteStream.CanTimeout]]** { get; set; }
* public [[bool|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]] **[[CanWrite|Facepunch.Steamworks.RemoteFileWriteStream.CanWrite]]** { get; set; }
* public [[Int64|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]] **[[Length|Facepunch.Steamworks.RemoteFileWriteStream.Length]]** { get; set; }
* public [[Int64|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]] **[[Position|Facepunch.Steamworks.RemoteFileWriteStream.Position]]** { get; set; }
* public [[int|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]] **[[ReadTimeout|Facepunch.Steamworks.RemoteFileWriteStream.ReadTimeout]]** { get; set; }
* public [[int|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]] **[[WriteTimeout|Facepunch.Steamworks.RemoteFileWriteStream.WriteTimeout]]** { get; set; }
