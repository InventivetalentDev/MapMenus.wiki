# Menu Scripts

## Basic Functions
There are a few functions which are called by the plugin, but you don't need to use any of them (you should, of course, use some or you won't have a menu).  
Since this is JavaScript, the function's parameters are also optional.

### init
```
function init(initArgs) {
}
```
This is the first function called when the menu is initialized. `ìnitArgs` are optional arguments passed from the create-command.  


### tick
```
function tick() {
}
```
This function is called every tick (obviously). 
The tick speed is specified in the menu options.  
This should be used to call the render functions.


### click
```
click(player, position, action) {
}
```
This function is called when a player clicks somewhere on the menu.  
`player` is the player who clicked. It's a script mirror of the default Bukkit player object, so all usual methods (like `sendMessage`, `getLocation`) are available.
`position` is the absolute x|y coordinate of the click.  
`action` is either 0 for right-click, or 1 for left-click.


### render
```
render(graphics, player) {
}
```
Now, this is the important part. This function is called by your own script, usually in `tick()`.  
`graphics` is a [Graphics2D](https://docs.oracle.com/javase/7/docs/api/java/awt/Graphics2D.html) object, you can read its documentation for all the methods.  
`player` is the player the menu is rendered for. This allows for per-player image customization.  



### hoverText
```
hoverText(player, x, y) {
}
```
This function allows you to display text when a player hovers over the menu item frames.  
`player` is the player looking at the frame.  
`x`/`y` is the position of the item frame. For example `0,1` would be the top row, second from the left.