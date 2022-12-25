Short sample scripts to demonstrate the functionality of the scripter.

### Rotate items based on X, Y location

```cs
// Loop through furni containing "brown dragon" in its name
foreach (var item in FloorItems
    .NamedLike("brown dragon")) {
  // Calculate direction based on x/y location
  // Either 2 ↘ or 4 ↙
  int dir = 2 + (item.X+item.Y) % 2 * 2;
  // Skip item if its direction already matches
  if (item.Direction == dir) continue;
  // Rotate the item with delay
  Move(item, item.Location, dir);
  Delay(150);
}
```
![Habbo_61bLDgPzz4](https://user-images.githubusercontent.com/58299468/209455065-1b2fa7b7-0d8d-496d-9a3b-13ef132ade9a.gif)

### Change state of all furni to a specific state
```cs
// Loop through furni containing "brown dragon" in its name
foreach (var item in FloorItems
    .NamedLike("brown dragon")) {
  // Skip item if its state already matches
  if (item.State == 1) continue;
  // Use the item to change its state
  UseFurni(item);
  Delay(150);
}
```
![Habbo_sFeRuPC20A](https://user-images.githubusercontent.com/58299468/209455051-945d9200-fa63-4d5f-9c31-54dcf249413d.gif)

### Move onto a color tile in front of your avatar when it turns green
```cs
// Whenever the state of a floor item changes
OnFloorItemDataUpdated(e => {
  var inFront = Self.Location + H.GetDirectionVector(Self.Direction);
  // If the color tile has turned green
  if (e.Item.State == (int)ColorTiles.Green &&
      // and it's in front of yourself
      e.Item.Location.XY == inFront) {
    // then move onto the tile
    Move(e.Item.Location);
  }
});
// Keep the script running
Wait();
```
![Habbo_a4B8ywrgDx](https://user-images.githubusercontent.com/58299468/209460916-7362682b-0673-40d7-9226-a5886870199c.gif)
