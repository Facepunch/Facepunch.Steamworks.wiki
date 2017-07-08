# AddScore
## Method
public [[bool|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]] **[[AddScore|Facepunch.Steamworks.Leaderboard.AddScore]]**( [[bool|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]] onlyIfBeatsOldScore, [[int|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]] score, [[Int32[]|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]] subscores, [[AddScoreCallback|Facepunch.Steamworks.Leaderboard.AddScoreCallback]] onSuccess, [[FailureCallback|Facepunch.Steamworks.Callbacks.FailureCallback]] onFailure );

### Summary
Add a score to this leaderboard.
Subscores are totally optional, and can be used for other game defined data such as laps etc.. although
they have no bearing on sorting at all
If onlyIfBeatsOldScore is true, the score will only be updated if it beats the existing score, else it will always
be updated.
Information about the newly submitted score is passed to the optional .


