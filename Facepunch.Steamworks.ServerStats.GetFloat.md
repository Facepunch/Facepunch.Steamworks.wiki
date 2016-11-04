# GetFloat
## Method
```
float GetFloat( ulong steamid, string name, float defaultValue )
```
## Summary
```
Get the named stat for this user. If getting the stat failed, will return
            defaultValue. You should have called Refresh for this userid - which downloads
            the stats from the backend. If you didn't call it this will always return defaultValue.
```
