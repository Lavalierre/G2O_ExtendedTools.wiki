* [Back](https://github.com/Lavalierre/G2O_ExtendedTools/wiki/Module---Player)
***

## void Player.setOnFloor()
This function will teleport character to the floor (mesh) wherever it was before.

**NOTE:** This function differs from the [original one](https://gothicmultiplayerteam.gitlab.io/docs/script-reference/client-side-functions/player/setPlayerOnFloor/) in that this one doesn't cares of height or if character is above ground or not, and it's working only for local player.

### Example
```C++
addEventHandler("onCommand", function(cmd, params)
{
   if (cmd == "floor")
      Player.setOnFloor();
});
```

## bool Player.isAboveFloor()
This function will return bool value which represents is player above floor (mesh/ground) or not.

### Returns
* `bool` - returns true if player is above floor/ground/mesh, otherwise returns false.

### Example
```C++
addEventHandler("onCommand", function(cmd, params)
{
   if (cmd == "help_me")
   {
      if (!Player.isAboveFloor())
      {
         Player.setOnFloor();
      }
   }
});
```

## string Player.getHand(int handId)
This function will return item instance which is slotted in the character's hand.

### Parameters
* `int` **handId** - represents character's [hand](https://gothicmultiplayerteam.gitlab.io/docs/script-reference/shared-constants/hand/)

### Returns
* `string` - returns item script instance. If there's no item in the hand, returns `"null"`.

### Example
```C++
addEventHandler("onCommand", function(cmd, params)
{
   if (cmd == "getitem")
      print("Item in your right hand is: " + Player.getHand(HAND_RIGHT));
});
```