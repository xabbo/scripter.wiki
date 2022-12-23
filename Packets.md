# Headers
Incoming and outgoing message headers can be accessed through the global `In` and `Out` variables:\
`In.Status`, `Out.Move`

Message names are based on the Unity client, however, you can still access a header by its Flash name.\
This is equivalent to the above:\
`In["UserUpdate"]`, `Out["MoveAvatar"]`

# Sending

Use the `Send` method to send packets to the server or client.\
You can append a number of arguments after the header which will be written to the packet.\
For those familiar with the G-Earth packet syntax, the equivalent will be included as a comment.

Sending the following packet will make your avatar shout:
```cs
Send(Out.Shout, "hello, world", 0); // {out:Shout}{s:"hello, world"}{i:0}
```

You can send packets to the client by specifying an incoming header as the first argument.\
The following will display a client-side chat bubble:
```cs
Send(In.Chat, 0, "hello, client", 0, 30, 0, 0); // {in:Chat}{i:0}{s:"hello, client"}{i:0}{i:30}{i:0}{i:0}
```

**Note:** _Sending packets with an invalid message header to the server will get you **banned**, but the Scripter won't allow you to do this unless you use an explicit header value with `Header.Out(value)` - you should never need to use this. The server generally ignores packets with invalid structure, however, you should still take care to only send correctly structured packets. If you send a packet with an invalid structure to the client it will cause it to crash, and you will need to reload._

# Receiving

Use the `Receive` method to receive packets.\
The first argument specifies which headers to receive, then optionally a timeout value in milliseconds, and whether or not to block the packet.

The following will receive a Chat packet, then display the message in the log:
```cs
var packet = Receive(In.Chat);
string message = packet.ReadString(4);
Log(message);
```

You can also 'receive' outgoing packets, which allows you to wait for an outgoing to be sent by the client and capture it.\
Specifying `block: true` lets you prevent the packet from being sent to the server after it is captured.\
The following will capture an outgoing movement packet, block it, and display the coordinates in the log:
```cs
using Xabbo; // temporarily needed for <= beta.120, includes the Packet.Read<> extension method
var packet = Receive(Out.Move, block: true);
var x, y = packet.Read<int, int>();
Log($"Blocked movement to x: {x}, y: {y}");
```