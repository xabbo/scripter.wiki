# Scripts

Scripts are `*.csx` files stored in the `%APPDATA%\xabbo\scripter\scripts` folder by default.

To name scripts and sort them into groups within the script list, use the following syntax at the top of the file:

```cs
/// @name Script name
/// @group Group name
```

I would also suggest using the following metadata at the top of the file:
* `/// @desc` - a short description about the script
* `/// @author` - the author of the script
* `/// @version` - the version of the script
* `/// @scripter` - the version of the scripter that the script was written for, e.g. `1.0.0-beta.120`
* `/// @roomid` - the ID of the room the script was written for, possibly a comma separated list of room IDs

# Logging

Use `Log(message)` to output a line to the script's log.

```cs
Log("Hello, scripter");
```

Use `Status(message)` to clear the log and display the specified message.\
This is useful for displaying frequently updating messages to indicate the status of a script.

# Delays

Use `Delay(ms)` to delay the script for the specified number of milliseconds.

The following will display a 5 second countdown from 5 to 1.
```cs
for (int i = 5; i > 0; i--) {
  Status($"{i}...");
  Delay(1000);
}
```

Calls to `Delay` can be interrupted if the script is cancelled.

Use `Wait()` to keep the script alive until the script is cancelled.\
This is the same as an infinite delay: `Delay(-1)`.

# Errors

Uncaught exceptions will display an error message in the script's output log.

```cs
throw Error("Something went wrong");
```