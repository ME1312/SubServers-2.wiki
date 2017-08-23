This page explains how to install and/or update the pre-releases of SubServers 2.

## SubServers.Bungee & SubServers.Sync
1. Download BungeeCord ([Link](https://www.spigotmc.org/link-forums/bungeecord.28/))
2. Download your favorite commit of SubServers.Bungee/SubServers.Sync ([Click Here](https://github.com/ME1312/SubServers-2/tree/master/Artifacts) for the latest commit)
3. Put them both in a folder together. It should now look like this:<br>
![Example Folder](https://s30.postimg.org/qhcx95jep/Screen_Shot_2016_12_15_at_4_30_15_PM.png)
4. If you are updating, make sure to update the files in `~/SubServers`, they wont reset themselves.
5. For SubServers.Sync, you must enter your SubData Direct information in `~/SubServers/sync.yml`
6. You can now launch SubServers via your terminal: `java -jar SubServers.Bungee.jar`
7. All SubServers.Bungee commands can be accessed in console using `/sub help`

## SubServers.Host
1. Download your favorite commit of SubServers.Host ([Click Here](https://github.com/ME1312/SubServers-2/tree/master/Artifacts) for the latest commit)
2. Put it in it's own folder
3. Start SubServers.Host (it should give you an error)
4. If your on a different network than SubServers.Bungee, Port forward the SubData Direct port (default `4391`) and whatever ports you would like to use for your server.
5. Open config.yml for SubServers.Bungee
6. Copy and Paste the default host config to add another host (optional)
7. Change `Driver` to `NETWORK`
8. Change `Address` to the address of where SubServers.Host will be
9. Open config.yml for SubServers.Host
10. Change `Settings > SubData > Name` to whatever you named this host in SubServers
11. Make sure SubData Client can connect to your SubData Server (using the ip and password in the config)
12. You can now startup your host
13. All SubServers.Host commands can be accessed in console by using `/help`

## SubServers.Client
1. Download your favorite commit of SubServers.Client ([Click Here](https://github.com/ME1312/SubServers-2/tree/master/Artifacts) for the latest commit)
2. Put SubServers.Client into your server's plugins 
3. If you are updating, make sure to update the files in `~/plugins/SubServers`, they wont reset themselves.
4. Start, then stop your server
5. Open config.yml
6. Change `Settings > SubData > Name` to whatever you named this server in BungeeCord/SubServers
7. Make sure SubData Client can connect to your SubData Server (using the ip and password in the config)
8. You can now startup your server
9. All SubServers.Client commands can be accessed in-game by using `/sub help`

## SubServers.Console
1. Download your favorite commit of SubServers.Console ([Click Here](https://github.com/ME1312/SubServers-2/tree/master/Artifacts) for the latest commit)
2. Put SubServers.Console into your proxy's plugins
3. Start your proxy
4. You can now access the commands `/popouts` and `/popoutc` for subservers and subcreator instances respectively