# Add
## Method
public [[bool|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]] **[[Add|Facepunch.Steamworks.Stats.Add]]**( [[string|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]] name, [[int|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]] amount, [[bool|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]] store );

### Summary
Adds this amount to the named stat. Internally this calls Get() and adds 
to that value. Steam doesn't provide a mechanism for atomically increasing
stats like this, this functionality is added here as a convenience.


