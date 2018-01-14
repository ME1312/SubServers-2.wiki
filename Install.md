This page explains how to install and/or update the pre-releases of SubServers 2. If you are updating to or from a pre-release version it is generally recommended to update all of your SubServers add-ons with versions from the same commit. If you are having problems starting SubServers, be sure to check that your configs are up to date.

### Prerequisites
These are the general requirements of SubServers for most platforms. Each machine running a SubServers app should be up to these standards.

__Windows__:
* [Java JDK 8 or above](http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html) ([with the PATH variable corrected as seen here](https://www.youtube.com/watch?v=OpOTVwETq74))
* [Git For Windows](https://git-for-windows.github.io)

__MacOS/Linux__:
* [Java JDK 8 or above](http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html)
* Make sure the following commands are installed on your system:
  * curl (or wget)
  * git

## SubServers.Bungee & SubServers.Sync
1. Download BungeeCord ([Link](https://www.spigotmc.org/link-forums/bungeecord.28/))
2. Download your favorite commit of SubServers.Bungee/SubServers.Sync ([Click Here](https://github.com/ME1312/SubServers-2/tree/master/Artifacts) for the latest commit)
3. Put them both in a folder together. It should now look like this:<br>
![Example Folder](https://s30.postimg.org/qhcx95jep/Screen_Shot_2016_12_15_at_4_30_15_PM.png)
4. For SubServers.Sync, you must enter your SubData Direct information in `~/SubServers/sync.yml`
5. You can now launch SubServers via your terminal: `java -jar SubServers.Bungee.jar`
6. All SubServers.Bungee commands can be accessed in console using `/sub help`

### Patching in BungeeCord
This is an extra set of steps you may need to do if SubServers cannot find BungeeCord.jar, despite it clearly being there. (This problem most commonly occurs in multicraft panels)
1. Download SubServers.Bungee.Patcher ([Click Here](https://github.com/ME1312/SubServers-2/tree/master/Artifacts) for the latest commit)
2. [Windows Only] Make sure your PATH is set correctly ([Click here](https://www.java.com/en/download/help/path.xml) for more details)
3. Open Bash in this folder and run this command: `sh SubServers.Bungee.Patcher.sh BungeeCord.jar SubServers.Bungee.jar`
4. Once finished, you should be able to use the SubServers.Patched.jar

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
3. Start, then stop your server
4. Open config.yml
5. Change `Settings > SubData > Name` to whatever you named this server in BungeeCord/SubServers
6. Make sure SubData Client can connect to your SubData Server (using the ip and password in the config)
7. You can now startup your server
8. All SubServers.Client commands can be accessed in-game by using `/sub help`

## SubServers.Console
1. Download your favorite commit of SubServers.Console ([Click Here](https://github.com/ME1312/SubServers-2/tree/master/Artifacts) for the latest commit)
2. Put SubServers.Console into your proxy's plugins
3. Start your proxy
4. You can now access the commands `/popouts` and `/popoutc` for subservers and subcreator instances respectively