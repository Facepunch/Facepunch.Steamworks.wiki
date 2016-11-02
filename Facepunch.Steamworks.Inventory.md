# Inventory

## Methods
##### `Definition` [[CreateDefinition|Facepunch.Steamworks.Inventory.CreateDefinition]]( `int` **id** )
*No documentation available*

##### `Result` [[Deserialize|Facepunch.Steamworks.Inventory.Deserialize]]( `Byte[]` **data**, `int` **dataLength** )
*No documentation available*

##### `void` [[Dispose|Facepunch.Steamworks.Inventory.Dispose]](  )
*No documentation available*

##### `Definition` [[FindDefinition|Facepunch.Steamworks.Inventory.FindDefinition]]( `int` **DefinitionId** )
*No documentation available*

##### `void` [[PlaytimeHeartbeat|Facepunch.Steamworks.Inventory.PlaytimeHeartbeat]](  )
Call this at least every two minutes, every frame doesn't hurt.
            You should call it when you consider it active play time.
            IE - your player is alive, and playing.
            Don't stress on it too much tho cuz it's super hijackable anyway.

##### `Single` [[PriceCategoryToFloat|Facepunch.Steamworks.Inventory.PriceCategoryToFloat]]( `string` **price** )
*No documentation available*

##### `void` [[Refresh|Facepunch.Steamworks.Inventory.Refresh]](  )
Call this to retrieve the items.
            Note that if this has already been called it won't
            trigger a call to OnUpdate unless the items have changed


##### Properties

## Fields
### OnUpdate
### Items
### SerializedItems
### SerializedExpireTime
### Definitions
