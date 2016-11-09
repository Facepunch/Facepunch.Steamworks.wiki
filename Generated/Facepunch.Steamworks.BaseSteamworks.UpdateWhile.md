# UpdateWhile
## Method
public [[void|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]] **[[UpdateWhile|Facepunch.Steamworks.BaseSteamworks.UpdateWhile]]**( [[Func&lt;bool&gt;|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]] func );

### Summary
Run Update until func returns false.
This will cause your program to lock up until it finishes.
This is useful for things like tests or command line utilities etc.


