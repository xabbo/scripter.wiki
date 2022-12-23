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