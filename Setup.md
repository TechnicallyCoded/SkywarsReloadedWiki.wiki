## Bukkit/Spigot
These are the setup steps for a single-server (bukkit/spigot) installation
1. **Before we start:** If you haven't already, follow the __[Installation Steps](https://github.com/TechnicallyCoded/SkywarsReloadedWiki/wiki/#installation)__ before setting up the plugin to be used.
2. **Set the spawn location:** Move to the world that will act as your Skywars Hub and type `/sw spawn`
3. **Create a new arena/map OR import an existing world as an arena:**
    * To create a new arena: `/swm create <name>` (replace `<name>` by a **unique** name for the arena)
    * To import an arena : `/swm import <folderName>` (replace `<folderName>` by the exact world name found in your Minecraft Server's folder)
4. **Save the arena:** `/swm save <name>` (replace `<name>` by the name you gave the arena)
5. **Register the arena:** `/swm register <name>` (replace `<name>` by the name you gave the arena)
6. **Join the arena you just created!** `/sw join`
7. (Optional) Force the game to start: `/sw start` (To test that everything works fine)

## Bungeecord
### NOT UP TO DATE - DO NOT USE AT THIS TIME
These are the setup steps for a multi-server (spigot/bungeecord) installation
1. **Before we start:** If you haven't already, follow the __[Installation Steps](https://github.com/TechnicallyCoded/SkywarsReloadedWiki/wiki/#installation)__ before setting up the plugin to be used.
2. **Turn bungeecord mode on:** Go to your plugins folder, then find Skywars and enter that. Now, open `config.yml` and modify this line `bungeeMode: false` --> `bungeeMode: true` (You must do this for every server you install the plugin on)
3. **Set the bungeecord lobby server:** The line immediately under the one you just modified should look like this `bungeeLobby: lobby`. Change "lobby" to the server name of the lobby. You can do `/server` to get a list of available names. (You must do this for every server you install the plugin on)
    * When editting the `config.yml` file of the lobby server, change `isLobbyServer: false` to `isLobbyServer: true` (Only on lobby server)
4. **Update the database settings:** Search the `config.yml` file for "database", then update all the information under that section.
5. **Save the config files**
6. **Restart all servers**