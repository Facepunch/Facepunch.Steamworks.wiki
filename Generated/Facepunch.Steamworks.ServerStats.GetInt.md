# GetInt
## Method
**[[int|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]]** [[GetInt|Facepunch.Steamworks.ServerStats.GetInt]]( **[[ulong|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]]** steamid, **[[string|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]]** name, **[[int|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]]** defaultValue )

## Summary
Get the named stat for this user. If getting the stat failed, will return
defaultValue. You should have called Refresh for this userid - which downloads
the stats from the backend. If you didn't call it this will always return defaultValue.
