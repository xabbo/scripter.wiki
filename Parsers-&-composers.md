[Xabbo.Core](https://github.com/b7c/Xabbo.Core) provides many parsers and composers that make it easy to parse and compose packets.\
Any `IComposable` object such as `FloorItem` can be passed into the `Send` method and its structure will be written to the packet.

# Client-side injection

Inject a client-side Pink Dragon Lamp at your current location:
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

Inject a client-side clone of yourself at your current location:
```cs
int idx = 123456;
Send(In.UsersInRoom, (LegacyShort)1, new RoomUser(idx, idx) {
  Name = Self.Name,
  Motto = Self.Motto,
  Figure = Self.Figure,
  Gender = Self.Gender,
  Location = Self.Location
});
// Direction isn't updated until the client receives a status update
Send(In.Status, (LegacyShort)1, new EntityStatusUpdate {
  Index = idx,
  Location = Self.Location,
  Direction = Self.Direction,
  HeadDirection = Self.CurrentUpdate.HeadDirection
});
```
