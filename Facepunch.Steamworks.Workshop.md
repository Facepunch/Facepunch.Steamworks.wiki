# Workshop

### Summary
```
Allows you to interact with Steam's UGC stuff (User Generated Content).
            To put simply, this allows you to upload a folder of files to Steam.
            
            To upload a new file use CreateItem. This returns an Editor object.
            This object is also used to edit existing items.
            
            To get a list of items you can call CreateQuery. From there you can download
            an item and retrieve the folder that it's downloaded to. 
            
            Generally there's no need to compress and decompress your uploads, so you should
            usually be able to use the content straight from the destination folder.
```

### Methods
* **Editor** [[CreateItem|Facepunch.Steamworks.Workshop.CreateItem]]( **ItemType** type )
* **Query** [[CreateQuery|Facepunch.Steamworks.Workshop.CreateQuery]](  )
* **void** [[Dispose|Facepunch.Steamworks.Workshop.Dispose]](  )
* **Editor** [[EditItem|Facepunch.Steamworks.Workshop.EditItem]]( **ulong** itemId )
* **Item** [[GetItem|Facepunch.Steamworks.Workshop.GetItem]]( **ulong** itemid )

### Properties

### Fields
