# Commit
## Method
```
void Commit( ulong steamid, Action\<bool\> Callback )
```
## Summary
Once you've set a stat change on a user you need to commit your changes.
You can do that using this function. The callback will let you know if
your action succeeded, but most of the time you can fire and forget.
