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

**Note:** _Sending packets with an invalid message header to the server will get you **banned**, but the Scripter won't allow you to do this unless you use an explicit header value with `Header.Out(value)` - you should never need to use this. The server generally ignores packets with invalid structure, however, you should still take care not to send them. If you send a packet with an invalid structure to the client it will cause it to crash, and you will need to reload._