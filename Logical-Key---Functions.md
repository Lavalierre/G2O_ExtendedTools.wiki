* [Back](https://github.com/Lavalierre/G2O_ExtendedTools/wiki/Module---Logical-Key)
***

## bool LogicalKey.bind(int logicalId, gameKeyId [, addGameKeyId])
This function will bind given physical keys to the specific logical key.

### Parameters:
* `int` **logicalId** - represents game's logical key id
* `int` **gameKeyId** - represents physical key id which will binded to the logical key
* `int` **addGameKeyId** - represents additional physical key id which will binded to the logical key. This parameter is optional.

### Returns:
* `bool` - returns true on successful bidning, otherwise returns false

### Example:
```C++
addEventHandler("onCommand", function(cmd, params)
{
   if (cmd == "bind_straight")
      LogicalKey.bind(LogicalKey.GAME_UP, KEY_W, KEY_UP);

   if (cmd == "bind_inverted")
      LogicalKey.bind(LogicalKey.GAME_UP, KEY_DOWN);
});
```

## bool LogicalKey.unbind(int logicalId)
This function will remove all bindings from given logical key.

### Parameters:
* `int` **logicalId** - represents game's logical key id

### Returns:
* `bool` - returns true on successful unbidning, otherwise returns false

### Example:
```C++
addEventHandler("onCommand", function(cmd, params)
{
   if (cmd == "stop")
      LogicalKey.unbind(LogicalKey.GAME_UP);
});
```

## array[] LogicalKey.get(int logicalId)
This function will return an array with binded key ids for given logical key.

### Parameters:
* `int` **logicalId** - represents game's logical key id

### Returns:
* `array` - returns an array, which filled with binded physical key ids

### Example:
```C++
addEventHandler("onCommand", function(cmd, params)
{
   if (cmd == "get")
   {
      local binds = LogicalKey.get(LogicalKey.GAME_SMOVE);
      for (local i = 0; i < binds.len(); i++)
         print("Binding #" + i + ": " + binds[i]);
   }
});
```

## void LogicalKey.reset(bool alternative)
This function will reset bindings to default settings.

### Parameters:
* `bool` **alternative** - represents layout: default or alternative.

### Example:
```C++
addEventHandler("onCommand", function(cmd, params)
{
   if (cmd == "reset")
      LogicalKey.reset(true);
});
```