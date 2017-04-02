[Back to BizArk.Core API Reference](BizArk.Core-API-Reference)

Provides a convenient and performant DateTime wrapper for handling remote date/time values (eg, the server date/time).

The time won't be accurate to the instant because it takes an indeterminate amount of time to fetch the time over the network and then initialize an instance of RemoteDateTime. However, it should be pretty close and stay close over time. It is recommended that the instance is updated every few minutes to ensure it stays close to the server time.

## Constructors
* `public RemoteDateTime(DateTime start)`

## Properties
* `public DateTime Start { get; }` - Gets the start time.
* `public TimeSpan Elapsed { get; }` - Gets the amount of time that has elapsed since this was started.
* `public DateTime Now { get; }` - Gets the value that represents the current DateTime on the remote machine.

## Examples
```c#
// Fetch the time from the server.
var svrTime = GetServerTime();
var remoteSvrTime = new RemoteDateTime(svrTime);

// Prints "Server time is 4/2/2017 4:01:30 PM"
Console.WriteLine($"Server time is {remoteSvrTime.Now}");
```