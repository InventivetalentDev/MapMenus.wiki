## Commands & Permissions

| Command                       | Permission            |
|:------------------------------|:----------------------|
|[/createmenu](#createmenu)     | mapmenus.create       |
|[/removemenu](#removemenu)     | mapmenus.remove       |
|[/listmenus](#listmenus)       | mapmenus.list         |
|[/reloadmenu](#reloadmenu)     | mapmenus.reloadmenu   |
|[/downloadmenu](#downloadmenu) | mapmenus.downloadmenu |  

All of the commands have multiple aliases.  
Type `/help <Command>` for more information.  



### /createMenu
`/createmenu <Name> <Script> [Args]`  
Create a new menu

* Name: Name of the menu to create
* Script: File the script is contained in (without extension)
* Args: (Optional) arguments to provide to the script  


### /removeMenu
`/removemenu <Name>`  
Remove a menu

* Name: Name of the menu to remove  


### /listMenus
`/listmenus [Script Regex]`  
Get a list of menus

* Script Regex: Regular expression to match script names. Defaults to `.*`  


### /reloadMenu
`/reloadmenu <Name>` 
Reload a menu script

* Name: Name of the menu to reload  


### /downloadMenu
`/downloadmenu <URL> <Name> [Menu|Component]`  
Download an external menu or component

* URL: URL of the file
* Name: Name to save the file as
* Menu|Component: Type of the download
