[Xabbo.Core](https://github.com/b7c/Xabbo.Core) provides many parsers and composers that make it easy to parse and compose packets.\
Any `IComposable` object such as `FloorItem` can be passed into the `Send` method and its structure will be written to the packet.

# Client-side injection

Inject a client-side Pink Dragon Lamp at the user's current location:
```cs
Send(In.ActiveObjectAdd, new FloorItem {
  Id = 123456,
  Kind = FurniData["rare_dragonlamp_pink"].Kind,
  Location = Self.Location,
  Direction = Self.Direction,
  OwnerId = 1,
  OwnerName = "xabbo scripter",
  Data = new LegacyData() {
    Flags = ItemDataFlags.IsLimitedRare,
    UniqueSerialNumber = 1,
    UniqueSeriesSize = 1337
  }
});
```

