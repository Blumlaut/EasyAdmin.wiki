This page will outline instructions on how to Update EasyAdmin between Versions


## Version 5.* -> 6.* and newer

### FiveM Keybinds

The ea_MenuButton convar has been changed and now requires a string for a key, as per [this docs entry](https://docs.fivem.net/docs/game-references/input-mapper-parameter-ids/keyboard/), as an example:

```
setr ea_MenuButton "289"
```

now becomes

```
setr ea_MenuButton "f2"
```

**Note:** This is a one-time action, once a player joins with that Keybind set they will have to change it from their Control Settings inside of FiveM, FiveM currently does not provide any way to override this for all players.

This **does not** apply to RedM.
