#  **Discord profiles**
>note: Profiles only work for synced users!
[Sync accounts](https://github.com/Norbit4/DiscordMc/wiki/Sync-accounts "Click")
#
### How works profiles?

command: /profile [mention]

![image](https://user-images.githubusercontent.com/46154743/181915116-61ff4bb0-2f47-4b64-9182-1651fe5c8e27.png)

when user is online in minecraft server:

![image](https://user-images.githubusercontent.com/46154743/181915185-7357f1db-4af4-42f8-acc2-7b40833731d3.png)

when user is offline in minecraft server:

![image](https://user-images.githubusercontent.com/46154743/181915209-b0103ecc-d7e8-4319-a0d0-5d7af10b6bf3.png)

>note: You may notice that some values ​​are displayed depending on the player's status!
#
### Configuration
You can change the information displayed in config:
```yml
embed-profile:
  - 'nick://{NICK}'
  - 'user:// {USER}'
  - 'status:// {STATUS}'
  - 'world:// {WORLD}'
  - 'loc:// X: {X} Y: {Y} Z: {Z}'
  - 'namemc:// {NAME_MC}'
```

> note: use "//" to separate lines -> line title//line description

placeholders:
>note: some placeholders are only displayed when the player is online!

| Placeholder  | Display |
| ------------- | ------------- |
| {NICK}  |  Always |
| {USER}  | Always  |
| {STATUS}  |  Always |
| {NAME_MC}  | Always  |
| {WORLD}  |  Online |
| {X}  |  Online |
| {Y}  |  Online |
| {Z}  |  Online |

***New placeholders coming soon!***

[PlaceholderAPI support](https://github.com/Norbit4/DiscordMc/wiki/PlaceholderApi-support "Click")