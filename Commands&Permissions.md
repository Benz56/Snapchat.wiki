## User Commands  
*The `snapchat.commands.open` is also needed to show up in the "FriendAdder" interface.*  

| Command | Permission | Description | Type |
| - | - | - | - |
| `/snapchat help` | `snapchat.commands.help` | Prints an informative help message | `Player/Console` |
| `/snapchat [open]` | `snapchat.commands.open` | Opens the Snapchat Main Interface/GUI; ***open** is optional* | `Player Only` |  
<br>

## Admin Commands  
***All of the below commands require the `snapchat.admin` permission.***  

| Command | Description | Type |
| - | - | - |
| `/snapchatadmin [help]` | Prints an informative help message; ***help** is optional* | `Player/Consoe` |
| `/snapchatadmin reload` | Reloads all configuration files | `Player/Console` |
| `/snapchatadmin info` | Displays version info and offers quick links for new versions and support. | `Player/Console` |
| `/snapchatadmin purge <table>` | Allows you to delete all data in either the `snaps` or `users` database table. Snaps contain all currently stored snaps. Users contains all information regarding each user and their friends and scores. | `Player/Console` |  
<br>

## Other Permissions
| Permission | Description |
| - | - |
| `snapchat.update` | All users with this permission are notified when a new Snapchat version is available on SpigotMc. |