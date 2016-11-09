# Workshop

### Summary
Allows you to interact with Steam's UGC stuff (User Generated Content).
To put simply, this allows you to upload a folder of files to Steam.

To upload a new file use CreateItem. This returns an Editor object.
This object is also used to edit existing items.

To get a list of items you can call CreateQuery. From there you can download
an item and retrieve the folder that it's downloaded to. 

Generally there's no need to compress and decompress your uploads, so you should
usually be able to use the content straight from the destination folder.




### Methods
* public [[Editor|Facepunch.Steamworks.Workshop.Editor]] **[[CreateItem|Facepunch.Steamworks.Workshop.CreateItem]]**( [[ItemType|Facepunch.Steamworks.Workshop.ItemType]] type );
* public [[Query|Facepunch.Steamworks.Workshop.Query]] **[[CreateQuery|Facepunch.Steamworks.Workshop.CreateQuery]]**(  );
* public [[void|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]] **[[Dispose|Facepunch.Steamworks.Workshop.Dispose]]**(  );
* public [[Editor|Facepunch.Steamworks.Workshop.Editor]] **[[EditItem|Facepunch.Steamworks.Workshop.EditItem]]**( [[ulong|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]] itemId );
* public [[Item|Facepunch.Steamworks.Workshop.Item]] **[[GetItem|Facepunch.Steamworks.Workshop.GetItem]]**( [[ulong|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]] itemid );
