This page explains how to install the SubServers apps. If you are having problems starting SubServers, be sure to check that your configs are up-to-date.

> **Topics on This Page:**<br>
> [SubServers.Bungee](https://github.com/ME1312/SubServers-2/wiki/Installation#SubServersBungee)<br>
> [SubServers.Host](https://github.com/ME1312/SubServers-2/wiki/Installation#SubServersHost)<br>
> [SubServers.Sync](https://github.com/ME1312/SubServers-2/wiki/Installation#SubServersSync)<br>
> [SubServers.Client](https://github.com/ME1312/SubServers-2/wiki/Installation#SubServersClient)<br>
> [SubServers.Console](https://github.com/ME1312/SubServers-2/wiki/Installation#SubServersConsole)<br>


## System Requirements
These are the general requirements for running SubServers apps on popular platforms.

### Requirements for Windows systems
* [Java Development Kit 8+](https://www.oracle.com/java/technologies/javase/javase-jdk8-downloads.html)
* [Git for Windows](https://gitforwindows.org/)

__Java doesn't install itself correctly on Windows.__<br>
So, if you're having trouble using SubServers, make sure your system doesn't have the following issues:
> If you are running a 64-bit system and downloaded from *java.com*, you will have received 32-bit java &ndash; which will cause you problems down the line. See if this happened to you by running `/sub version` and verifying that the value in [brackets] is the same for both Windows and Java. If it is not, download the right version for your system from *oracle.com* directly.

> Java does not make all development commands accessible in the command prompt like it does on other platforms for some reason. As such, commands like `jar`, that are used by the *SubServers Library Patcher*, will fail to work properly. To correct this issue, follow [this instructional video](https://www.youtube.com/watch?v=OpOTVwETq74) on how to add the missing commands to your system's PATH variable.

### Requirements for MacOS and Unix-based systems
* [Java Development Kit 8+](https://www.oracle.com/java/technologies/javase/javase-jdk8-downloads.html)
* The following additional commands need to be available in the command line:
  * `curl` or `wget`
  * `git`
  * `bash`
  * `setsid` (optional)

## SubServers.Bungee
The main SubServers 2 app is known as SubServers.Bungee. If you came from that page, this is what you're looking for.<br>
**Please make sure your system meets the requirements above before continuing.**

1. Download BungeeCord ([Link](https://www.spigotmc.org/link-forums/bungeecord.28/))
2. Name it `BungeeCord.jar` (case-sensitive)
3. Download your favorite commit of SubServers.Bungee ([Click Here](https://dev.me1312.net/jenkins/job/SubServers%20Platform/) for the latest commit)
4. Put them both in a folder together
5. You can now launch SubServers.Bungee via your terminal: `java -jar SubServers.Bungee.jar`
6. All commands can be accessed in console using `/sub help`

### Tips for first-time users of SubServers
* The host included by default is `~`
* The first server you create should be named `Lobby` so that we know where to send players when they first join. You can change this setting in BungeeCord's own `config.yml`

### Patching in BungeeCord
This is an extra set of steps you may need to do if SubServers.Bungee cannot find BungeeCord.jar, despite it clearly being there. (This problem most commonly occurs in multicraft panels)
1. For Windows users, put the path to your JDK in your PATH variable. ([Click Here](https://www.youtube.com/watch?v=OpOTVwETq74) for a tutorial)
2. Download SubServers.Patcher ([Click Here](https://dev.me1312.net/jenkins/job/SubServers%20Platform/) for the latest commit)
3. Open Bash in this folder and run this command: `sh SubServers.Patcher.sh BungeeCord.jar SubServers.Bungee.jar`
4. Once finished, you should be able to use the SubServers.Patched.jar on its own

## SubServers.Host
This installation can be confusing to those who are not tech savvy, so a [video version of these instructions is available here.](https://www.youtube.com/watch?v=CFuiMgN--yM)

1. Download your favorite commit of SubServers.Host ([Click Here](https://dev.me1312.net/jenkins/job/SubServers%20Platform/) for the latest commit)
2. Put it in a folder
3. Start SubServers.Host (it should give you an error)
4. If your on a different network than SubServers.Bungee:<br>
  4.1. Port forward the SubData Direct port (default `4391`).<br>
  4.2. Port forward a range of ports to use with servers hosted by SubServers.Host
5. Open config.yml for SubServers.Bungee
6. Copy and Paste the default host config to add another host (optional)
7. Change `Driver` to `NETWORK`
8. Change `Address` to the address of where SubServers.Host will be
9. Open config.yml for SubServers.Host
10. Tell it how to connect to SubData<br>
  10.1. Don't forget the [extra encryption instructions](https://github.com/ME1312/SubServers-2/wiki/SubData#connecting-to-subdata) provided to you by SubServers.Bungee at startup<br>
  10.2. Change `Settings > SubData > Name` to whatever you named this host in SubServers.Bungee's config.yml
11. You can now start up your host
12. All SubServers.Host commands can be accessed in console by using `/help`

## SubServers.Sync
### Velocity Instructions
1. Download your favorite commit of SubServers.Sync ([Click Here](https://dev.me1312.net/jenkins/job/SubServers%20Platform/) for the latest commit)
2. Put it in Velocity's plugins folder
3. Start, then stop your proxy
4. Open sync.yml
5. Tell it how to connect to SubData<br>
  5.1. Don't forget the [extra encryption instructions](https://github.com/ME1312/SubServers-2/wiki/SubData#connecting-to-subdata) provided to you by SubServers.Bungee at startup<br>
  5.2. Change `Settings > SubData > Name` to whatever you want this proxy to be called (optional)
6. You can now start up your proxy
7. All commands can be accessed in console using `/sub help`

### BungeeCord Instructions
1. Download BungeeCord ([Link](https://www.spigotmc.org/link-forums/bungeecord.28/))
2. Name it `BungeeCord.jar` (case-sensitive)
3. Download your favorite commit of SubServers.Sync ([Click Here](https://dev.me1312.net/jenkins/job/SubServers%20Platform/) for the latest commit)
4. Put them both in a folder together
5. Start SubServers.Sync (it should give you an error)
6. Open sync.yml
7. Tell it how to connect to SubData<br>
  7.1. Don't forget the [extra encryption instructions](https://github.com/ME1312/SubServers-2/wiki/SubData#connecting-to-subdata) provided to you by SubServers.Bungee at startup<br>
  7.2. Change `Settings > SubData > Name` to whatever you want this proxy to be called (optional)
8. You can now launch SubServers.Sync via your terminal: `java -jar SubServers.Sync.jar`
9. All commands can be accessed in console using `/sub help`

### Patching in BungeeCord
This is an extra set of steps you may need to do if SubServers.Sync cannot find BungeeCord.jar, despite it clearly being there. (This problem most commonly occurs in multicraft panels)
1. For Windows users, put the path to your JDK in your PATH variable. ([Click Here](https://www.youtube.com/watch?v=OpOTVwETq74) for a tutorial)
2. Download SubServers.Patcher ([Click Here](https://dev.me1312.net/jenkins/job/SubServers%20Platform/) for the latest commit)
3. Open Bash in this folder and run this command: `sh SubServers.Patcher.sh BungeeCord.jar SubServers.Sync.jar`
4. Once finished, you should be able to use the SubServers.Patched.jar on its own

## SubServers.Client
1. Download your favorite commit of SubServers.Client ([Click Here](https://github.com/ME1312/SubServers-2/tree/master/Artifacts) for the latest commit)
2. Put SubServers.Client into your server's plugins folder
3. Start, then stop your server
4. Open config.yml
5. Tell it how to connect to SubData<br>
  5.1. Don't forget the [extra encryption instructions](https://github.com/ME1312/SubServers-2/wiki/SubData#connecting-to-subdata) provided to you by SubServers.Bungee at startup<br>
  5.2. Change `Settings > SubData > Name` to whatever you named this server in BungeeCord/SubServers (optional, unless otherwise specified)
6. You can now start up your server
7. All SubServers.Client commands can be accessed in-game by using `/sub help`

## SubServers.Console
1. Download your favorite commit of SubServers.Console ([Click Here](https://dev.me1312.net/jenkins/job/SubServers%20Platform/) for the latest commit)
2. Put SubServers.Console into your proxy's plugins
3. You can now start up your proxy
4. You can now access the commands `/popout` and `/autopopout`