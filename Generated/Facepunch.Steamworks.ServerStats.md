# ServerStats

### Summary
```
Allows getting and setting stats on users from the gameserver. These stats
should have been set up on the Steamworks website for your app.
```

### Methods
* **[[void|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]]** [[Commit|Facepunch.Steamworks.ServerStats.Commit]]( **[[ulong|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]]** steamid, **[[Action&lt;bool&gt;|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]]** Callback )
* **[[float|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]]** [[GetFloat|Facepunch.Steamworks.ServerStats.GetFloat]]( **[[ulong|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]]** steamid, **[[string|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]]** name, **[[float|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]]** defaultValue )
* **[[int|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]]** [[GetInt|Facepunch.Steamworks.ServerStats.GetInt]]( **[[ulong|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]]** steamid, **[[string|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]]** name, **[[int|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]]** defaultValue )
* **[[void|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]]** [[Refresh|Facepunch.Steamworks.ServerStats.Refresh]]( **[[ulong|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]]** steamid, **[[Action&lt;bool&gt;|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]]** Callback )
* **[[bool|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]]** [[Set|Facepunch.Steamworks.ServerStats.Set]]( **[[ulong|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]]** steamid, **[[string|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]]** name, **[[int|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]]** stat )
* **[[bool|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]]** [[Set|Facepunch.Steamworks.ServerStats.Set]]( **[[ulong|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]]** steamid, **[[string|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]]** name, **[[float|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]]** stat )
