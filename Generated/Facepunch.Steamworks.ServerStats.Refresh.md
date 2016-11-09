# Refresh
## Method
public [[void|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]] **[[Refresh|Facepunch.Steamworks.ServerStats.Refresh]]**( [[ulong|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]] steamid, [[Action&lt;bool&gt;|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]] Callback );

### Summary
Retrieve the stats for this user. If you pass a callback function in
this will be called when the stats are recieved, the bool will signify whether
it was successful or not.


