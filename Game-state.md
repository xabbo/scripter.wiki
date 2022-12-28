The scripter keeps track of game state by processing incoming packets,\
and provides an interface for scripts to access information about the current game state.

The status of some basic game state information can be confirmed in the status bar:\
![image](https://user-images.githubusercontent.com/58299468/209298964-0180ac61-2986-4f22-9465-477b8ffc3fff.png)\
This shows the number of users, bots, pets and furni, the room state, whether the user's data has been loaded, and the game connection state.

# User

The scripter tracks various information about the current user:

```cs
if (UserData is null) {
  Log("User data is not loaded");
} else {
  Log($"Your ID is: {UserId}");
  Log($"Your username is: {UserName}");
  Log($"Your motto is: {UserMotto}");
  Log($"Your figure string is: {UserFigure} ({UserGender})");
  Log($"You have: {UserCredits} credits, {UserDiamonds} diamonds, and {UserDuckets} duckets");
}
```

You can change your motto with `SetUserMotto(motto)` and clothing with `SetUserFigure(figureString[, gender])`.

# Room

The scripter tracks whether the user is in a room, the current room's information, its floor plan, heightmap, furni, users, pets and bots.\
`IsInRoom` will return whether the user is in a room or not.
You can access the state of the current room with `Room`.

```cs
if (IsInRoom) {
  Log($"You are currently in room: {Room.Name}, owned by {Room.OwnerName}");
} else {
  Log($"You are not currently in a room.");
}
```

# Entities

All entities (users, pets & bots) in a room are tracked. `Entities` allows you to access all entities in the room.\
To access specific types of entities you can use `Users`, `Pets` and `Bots`.

```cs
Log($"There are {Entities.Count()} entities in the room");
Log($"Users: {Users.Count()}");
Log($"Pets: {Pets.Count()}");
Log($"Bots: {Bots.Count()}");
```

You can get an entity, user, pet or bot in the room by its ID, index or name with:\
`GetEntity(index)`, `GetUser(index)`, `GetPet(index)` etc.\
`GetUser("name")` and `GetUserById(id)`.

Log the name and motto of all users in the room:
```cs
foreach (var user in Users)
  Log($"{user.Name}: {user.Motto}");
```

# Furni

You can access all furni in the room with `Furni`, floor items with `FloorItems` and wall items with `WallItems`.

If we place a Brown Dragon Lamp in the room we can retrieve the instance of it with the following:
```cs
var dragon = FloorItems.Named("brown dragon lamp").FirstOrDefault();
if (dragon is null)
  throw Error("Item was not found");
Log($"Found item at {dragon.Location}");
```

We can also access various information about the item from furni data using extension methods such as:
```cs
Log(dragon.GetName()); // "Brown Dragon Lamp"
Log(dragon.GetIdentifier()); // "rare_colourable_dragonlamp*4"
Log(dragon.GetLine()); // "rare"
Log(dragon.GetInfo()); // an instance of FurniInfo which contains all properties from furni data
```

Log the count and name of all furni in the room:
```cs
foreach (var (descriptor, furni) in Furni
    .GroupBy(furni => furni.GetDescriptor())
    .OrderByDescending(group => group.Count())) {
  Log($"{furni.Count(),4:N0} x {descriptor.GetName()}");
}
```
`GetDescriptor` returns the type (floor/wall), kind (furni id), and variant (for posters) of the item.\
Since we use this as the key for grouping, we separate items into groups of each unique furni type.\
We can also call `GetName` on the descriptor like any other item to get the name of the item from furni data.

# Inventory

...

# Trade

...
