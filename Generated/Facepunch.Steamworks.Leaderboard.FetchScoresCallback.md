# FetchScoresCallback

### Summary
Callback invoked by  when
a query is complete.



### Constructors
* public **[[FetchScoresCallback|Facepunch.Steamworks.Leaderboard.FetchScoresCallback.FetchScoresCallback.1]]**( [[object|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]] object, [[IntPtr|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]] method );

### Methods
* public [[IAsyncResult|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]] **[[BeginInvoke|Facepunch.Steamworks.Leaderboard.FetchScoresCallback.BeginInvoke]]**( [[Entry[]|Facepunch.Steamworks.Leaderboard.Entry]] results, [[AsyncCallback|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]] callback, [[object|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]] object );
* public [[void|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]] **[[EndInvoke|Facepunch.Steamworks.Leaderboard.FetchScoresCallback.EndInvoke]]**( [[IAsyncResult|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]] result );
* public [[void|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]] **[[Invoke|Facepunch.Steamworks.Leaderboard.FetchScoresCallback.Invoke]]**( [[Entry[]|Facepunch.Steamworks.Leaderboard.Entry]] results );

### Properties
* public [[MethodInfo|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]] **[[Method|Facepunch.Steamworks.Leaderboard.FetchScoresCallback.Method]]** { get; set; }
* public [[object|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]] **[[Target|Facepunch.Steamworks.Leaderboard.FetchScoresCallback.Target]]** { get; set; }
