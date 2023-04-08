#  **Discord profiles**
>note: Profiles only work for synced users!
[Sync accounts](https://github.com/Norbit4/DiscordMc/wiki/Sync-accounts "Click")
#
### How works profiles?

command: /profile [mention]

![image](https://user-images.githubusercontent.com/46154743/181915116-61ff4bb0-2f47-4b64-9182-1651fe5c8e27.png)

when user is online in minecraft server:

![image](https://user-images.githubusercontent.com/46154743/230742586-5a20d102-bcdf-4ce2-919f-538856fa94e6.png)

when user is offline in minecraft server:

![image](https://user-images.githubusercontent.com/46154743/230742599-e3ce666c-d03b-45e6-a297-d71f41f5a717.png)


>note: You may notice that some values ​​are displayed depending on the player's status!
#
### Configuration
You can change the information displayed in config:
```yml
embed-profile-title: 'Profile'

embed-profile-online:
  # 'TITLE//DESC'
  - 'nick:// %player_name%'
  - 'status:// Online'
  - 'world:// %player_world%'
  - 'loc:// X: %player_x% Y: %player_y% Z: %player_z%'

embed-profile-offline:
  # 'TITLE//DESC'
  - 'nick:// %player_name%'
  - 'status:// Offline'
```

> note: use "//" to separate lines -> line title//line description

To use placeholders you need install PlaceholderAPI

[PlaceholderAPI support](https://github.com/Norbit4/DiscordMc/wiki/PlaceholderApi-support "Click")