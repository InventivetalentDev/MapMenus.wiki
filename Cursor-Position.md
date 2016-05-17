# Cursor Position

The Cursor Position represents the x|y coordinate a player is looking at on a menu.  

You can retrieve it by calling this function:
```
menu.getCursorPosition(player);
```  
Note that it can return `null`, which indicates that the specified players is
* `null`
* not online
* in a different world
* not looking at the menu