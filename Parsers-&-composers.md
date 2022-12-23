[Xabbo.Core](https://github.com/b7c/Xabbo.Core) provides many parsers and composers that make it easy to parse and compose packets.

# Client-side injection

The following will inject a client-side Pink Dragon Lamp at the user's current location:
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