# Trigger
## Method
public [[bool|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]] **[[Trigger|Facepunch.Steamworks.Achievements.Trigger]]**( [[string|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]] identifier, [[bool|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]] apply );

### Summary
Unlock an achievement by identifier. If apply is true this will happen as expected
and the achievement overlay will popup etc. If it's false then you'll have to manually
call Stats.StoreStats() to actually trigger it.


