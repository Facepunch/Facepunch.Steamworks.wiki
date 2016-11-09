# UpdateWhile
## Method
```
void UpdateWhile( Func\<bool\> func )
```
## Summary
Run Update until func returns false.
This will cause your program to lock up until it finishes.
This is useful for things like tests or command line utilities etc.
