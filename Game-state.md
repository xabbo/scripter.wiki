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

...

# Furni

...

# Inventory

...