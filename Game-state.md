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

# Inventory

...

# Trade

...
