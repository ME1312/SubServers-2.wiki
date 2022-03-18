This page defines all the commands provided by SubServers apps across your network and their permissions where they apply.<br>

> **Topics on This Page:**<br>
> [BungeeCord Commands](https://github.com/ME1312/SubServers-2/wiki/Commands-and-Permissions#BungeeCord-Commands)<br>
> [SubServers Commands](https://github.com/ME1312/SubServers-2/wiki/Commands-and-Permissions#SubServers-Commands)<br>
> [Selecting Multiple Servers](https://github.com/ME1312/SubServers-2/wiki/Commands-and-Permissions#Selecting-Multiple-Servers)<br>
> [Using Server Signs](https://github.com/ME1312/SubServers-2/wiki/Commands-and-Permissions#Using-Server-Signs)<br>

### BungeeCord Commands

SubServers does provide for some of the more well-known BungeeCord commands as well as its own for a more seamless experience. For more information about these commands and their permissions, please visit the [BungeeCord Wiki](https://www.spigotmc.org/wiki/bungeecord-commands/).<br><br>

# SubServers Commands
**Permission:** `subservers.command`<br>

This is the main group of commands provided by SubServers that are intended for use by server admins.<br>

For in-game users, these commands are all handled by SubServers.Client. So when applying these permissions, apply them on the servers, not the proxies. The above permission is required to access any commands in this section as a whole.<br>

> **Command Descriptions:**<br>
> [/sub](https://github.com/ME1312/SubServers-2/wiki/Commands-and-Permissions#sub)<br>
> [/sub help](https://github.com/ME1312/SubServers-2/wiki/Commands-and-Permissions#sub-help)<br>
> [/sub version](https://github.com/ME1312/SubServers-2/wiki/Commands-and-Permissions#sub-version)<br>
> [/sub reload](https://github.com/ME1312/SubServers-2/wiki/Commands-and-Permissions#sub-reload)<br>
> [/sub list](https://github.com/ME1312/SubServers-2/wiki/Commands-and-Permissions#sub-list)<br>
> [/sub info](https://github.com/ME1312/SubServers-2/wiki/Commands-and-Permissions#sub-info)<br>
> [/sub start](https://github.com/ME1312/SubServers-2/wiki/Commands-and-Permissions#sub-start)<br>
> [/sub restart](https://github.com/ME1312/SubServers-2/wiki/Commands-and-Permissions#sub-restart)<br>
> [/sub stop](https://github.com/ME1312/SubServers-2/wiki/Commands-and-Permissions#sub-stop)<br>
> [/sub terminate](https://github.com/ME1312/SubServers-2/wiki/Commands-and-Permissions#sub-terminate)<br>
> [/sub command](https://github.com/ME1312/SubServers-2/wiki/Commands-and-Permissions#sub-command)<br>
> [/sub sudo](https://github.com/ME1312/SubServers-2/wiki/Commands-and-Permissions#sub-sudo)<br>
> [/sub teleport](https://github.com/ME1312/SubServers-2/wiki/Commands-and-Permissions#sub-teleport)<br>
> [/sub create](https://github.com/ME1312/SubServers-2/wiki/Commands-and-Permissions#sub-create)<br>
> [/sub update](https://github.com/ME1312/SubServers-2/wiki/Commands-and-Permissions#sub-update)<br>
> [/sub delete](https://github.com/ME1312/SubServers-2/wiki/Commands-and-Permissions#sub-delete)<br>

<br>

## /sub
**Aliases:** `sub`, `subserver`, `subservers`<br>
**Permission:** `subservers.interface`<br><br>

When entered with no additional arguments, this command will attempt to open a visuals-based way of interacting with the server manager. If you don't have permission to do so, or if a GUI is not available, it will instead send you the same thing `/sub help` does.<br><br>


## /sub help
<br>

Sends you a concise, helpful list of many of the commands you see here.<br><br>


## /sub version
**Aliases:** `ver`, `version`<br><br>

Sends you versioning info about a SubServers App and the platforms it runs on. Useful for troubleshooting your SubServers network.<br>

This info will differ depending on where you send the command. Sending the command in-game and entering it in BungeeCord's console, for example, will produce different results.<br><br>


## /sub reload
**Exclusive To:** `SubServers.Bungee`<br>
**Usage:** `/sub reload [hard|bungee|servers|templates]`<br>
**Examples:**<br>
&nbsp; &nbsp; `/sub reload`<br>
&nbsp; &nbsp; `/sub reload templates`<br><br>

Reloads the specified portion of SubServers.Bungee and its connected apps. Use this command to avoid restarting all the time.<br>

Although it may accept many values, this command only has 4 reload modes:<br>
 **->** `templates`: Reloads/Resends template data only<br>
 **->** `servers`: Reloads SubServers' configs and searches for new servers<br>
 **->** `bungee`: Reloads BungeeCord, SubServers, and your plugins (`/greload` uses this mode)<br>
 **->** `hard`: Reloads BungeeCord, SubServers, and your plugins, discarding existing data from memory<br><br>


## /sub list
<br>

Sends you information about all known objects within SubServers in a detailed, yet concise, list format. This includes objects like: Proxies, Hosts, Groups, Servers and Subservers; the relationships between them; and their statuses.<br><br>


## /sub info
**Aliases:** `info`, `status`<br>
**Usage:** `/sub info [proxy|host|group|server|player] <Name>`<br>
**Examples:**<br>
&nbsp; &nbsp; `/sub info Server1`<br>
&nbsp; &nbsp; `/sub info server Server1`<br><br>

Sends you all relevant information about a specific object within SubServers. This command can be really useful in troubleshooting. If you need a more in-depth look at an object than `/sub list` can give you, this is how you get it.<br>

If, for whatever reason, you have objects that share the same name, you can specify the type of object you are looking for as well. Specifying a type also makes the command faster since it doesn't have to search all object types.<br><br>


## /sub start
**Permission:** `subservers.subserver.<SubServers>.start`<br>
**Usage:** `/sub start <Subservers>`<br>
**Examples:**<br>
&nbsp; &nbsp; `/sub start Server1`<br><br>

Starts one or more subservers on the network.<br><br>


## /sub restart
**Permission:** `subservers.subserver.<SubServers>.stop` and `subservers.subserver.<SubServers>.start`<br>
**Usage:** `/sub restart <Subservers>`<br>
**Examples:**<br>
&nbsp; &nbsp; `/sub restart Server1`<br><br>

Starts or restarts one or more subservers on the network.<br><br>


## /sub stop
**Permission:** `subservers.subserver.<SubServers>.stop`<br>
**Usage:** `/sub stop <Subservers>`<br>
**Examples:**<br>
&nbsp; &nbsp; `/sub stop Server1`<br><br>

Stops one or more subservers on the network.<br><br>


## /sub terminate
**Aliases:** `kill`, `terminate`<br>
**Permission:** `subservers.subserver.<SubServers>.terminate`<br>
**Usage:** `/sub terminate <Subservers>`<br>
**Examples:**<br>
&nbsp; &nbsp; `/sub terminate Server1`<br><br>

Forcefully stops one or more subservers on the network.<br>

Stopping subservers in this way can make you lose unsaved data though, so it is generally not recommended to use this command unless a server stops responding.<br><br>


## /sub command
**Aliases:** `cmd`, `command`<br>
**Permission:** `subservers.subserver.<Servers>.command`<br>
**Usage:** `/sub command <Servers> <Command> [Args...]`<br>
**Examples:**<br>
&nbsp; &nbsp; `/sub command Server1 version`<br>
&nbsp; &nbsp; `/sub command Server1 op Notch`<br>
&nbsp; &nbsp; `/sub command Server1 say Hello World!`<br><br>

Sends a command to the console of one or more servers on the network.<br><br>


## /sub sudo
**Aliases:** `sudo`, `screen`<br>
**Exclusive To:** `SubServers.Bungee`<br>
**Usage:** `/sub sudo <Subserver>`<br>
**Examples:**<br>
&nbsp; &nbsp; `/sub sudo Server1`<br><br>

Takes control over a subserver on the network in a more direct fashion. All commands sent after this one will be forwarded to the console of the subserver as-is, allowing you to send multiple commands more easily. Additionally, any further log messages from other subservers will be muted while in sudo.<br>

To return to the BungeeCord console from sudo, type `exit`.<br><br>


## /sub teleport
**Aliases:** `tp`, `teleport`<br>
**Exclusive To:** `SubServers.Client`<br>
**Permission:** `subservers.teleport`, `subservers.teleport-others`<br>
**Usage:** `/sub teleport [Player] <Server>`<br>
**Examples:**<br>
&nbsp; &nbsp; `/sub teleport Server1`<br>
&nbsp; &nbsp; `/sub teleport Notch Server1`<br>
&nbsp; &nbsp; `/sub teleport @p Server1`<br><br>

Server-side teleportation command; teleports a player on this server to another server on the network.<br>

This is different from proxy-side teleportation commands, like `/server` and `/send`, because the execution is handled on the side of the server. Additionally, the command is limited to only selecting players that are on same the server it is being ran on. Because of these limitations, it is hidden from the help menu.<br>

Unlike the other commands in this group, granting `subservers.command` is not required. This is because, despite not being used directly by players, you may find a situation where they'd need to be able to pass the permission check for this command.<br>

### Usage in Command Blocks
Aside from usage in other server-side plugins, Command Blocks are pretty much the de facto reason for this command's existence. Among other creative uses, you could do things like creating portals by using this command.<br>

Spigot servers do not handle command block selectors correctly at this time. To use this command effectively in a command block, you should install [CommandHook](https://www.spigotmc.org/resources/commandhook.61415/) on your servers.<br><br>

## /sub create
**Permission:** `subservers.host.<Hosts>.create`<br>
**Usage:** `/sub create <Name> <Host> <Template> [Version] [Port]`<br>
**Examples:**<br>
&nbsp; &nbsp; `/sub create Server2 Host1 MyTemplate`<br>
&nbsp; &nbsp; `/sub create Server2 Host1 Vanilla 1.12.2`<br>
&nbsp; &nbsp; `/sub create Server2 Host1 Vanilla 1.12.2 25567`<br><br>

Creates a subserver using the specified template on the specified host. For more information about this process, see the [SubCreator](https://github.com/ME1312/SubServers-2/wiki/SubCreator) page.<br>

The version argument is template-dependent in this command, meaning that it is only required if your template requires it. Similarly, it will only be used if your template uses it.<br><br>


## /sub update
**Aliases:** `update`, `upgrade`<br>
**Permission:** `subservers.subserver.<SubServers>.update`<br>
**Usage:** `/sub update <SubServers> [[Template] <Version>]`<br>
**Examples:**<br>
&nbsp; &nbsp; `/sub update Server2`<br>
&nbsp; &nbsp; `/sub update Server2 1.14.4`<br>
&nbsp; &nbsp; `/sub update Server2 Paper 1.14.4`<br><br>

Updates one or more subservers on the network. For more information about this process, see the [SubCreator](https://github.com/ME1312/SubServers-2/wiki/SubCreator) page.<br>

Like in `/sub create`, the version argument is template-dependent in this command, meaning that it is only required if your template requires it. Similarly, it will only be used if your template uses it. Additionally, your template might not support updating at all. If this is the case, the command will fail.<br>

When selecting multiple servers, keep in mind that some templates use this command to rebuild their cache, like the default templates `Spigot` and `Vanilla`. In such cases, you would want to update a single server first to rebuild the cache and then update the rest in bulk.<br>

Lastly, this command can also be used to change the template of a subserver. Changing a template in this way will overwrite settings in `servers.yml` as if the template had the `Update-Settings` build option enabled because, most of the time, it wouldn't work otherwise. <br><br>


## /sub delete
**Aliases:** `del`, `delete`, `remove`<br>
**Permission:** `subservers.subserver.<SubServers>.delete`<br>
**Usage:** `/sub delete <Subservers>`<br>
**Examples:**<br>
&nbsp; &nbsp; `/sub delete Server2`<br><br>

Removes one or more subservers from the network and moves its files to the `Recently Deleted` folder.<br>

It should be noted that this is functionally the same internally as the API methods starting with `.recycle`, which are different from the API methods starting with `.delete` that actually permanently delete a server's files on disk.<br>

Even so, due to the destructive nature of this command, it is not available for in-game users by default. Should you choose to enable this, it will require you to have its permission assigned to you directly as it is not included in the wildcard permission.<br><br>


# Selecting Multiple Servers
Some commands on this page allow you to perform the same action on multiple servers without having to retype the command every time. In a similar fashion, some permissions can use these same methods to grant a permission on multiple servers.<br><br>

**Selecting a Server:**<br>
This is as easy as it gets. We will be using this example throughout this section.<br>
```
/sub cmd Server1 say Hello World!
```
<br>

**Selecting multiple Servers:**<br>
If you just want to select multiple servers, this will do the job. It's essentially just a comma separated list. Although, if you have to select these same servers frequently, you may want to check out the methods after this one. Also, this method cannot be used in permissions.
```
/sub cmd Server1, Server2, Server3 say Hello World!
```
<br>

**Selecting all Servers:**<br>
If you felt like broadcasting that command to all servers, you can select all of them with this wildcard symbol.
```
/sub cmd * say Hello World!
```
<br>

**Selecting the Server you are currently on:**<br>
Speaking of wildcard symbols, this one is used to select the server you are currently on. However, this is only available when you are in-game, and it can't be used in permissions.
```
/sub cmd . say Hello World!
```
<br>

## Selecting Multiple Servers using Groups
You can also use groups to select servers. To begin selecting using groups, type a `:` before whatever you are trying to select. Many of the methods and limitations beyond that point are the same as they were in the last section.

**Selecting all Servers that belong to a specific Group:**<br>
```
/sub cmd :Group1 say Hello World!
```
<br>

**Selecting all Servers that belong to at least one of multiple Groups:**<br>
```
/sub cmd :Group1, :Group2, :Group3 say Hello World!
```
<br>

**Selecting all Servers that belong to at least one Group:**<br>
```
/sub cmd :* say Hello World!
```
<br>

**Selecting all Servers that the server you are currently on shares a Group with:**<br>
```
/sub cmd :. say Hello World!
```
<br>

## Selecting Multiple Subservers using Hosts
Lastly, you can select subservers using their hosts. To begin selecting using hosts, type `::` before whatever you are trying to select. Many of the methods and limitations beyond that point are the same as they were in the last two sections.

**Selecting all Subservers that belong to a specific Host:**<br>
```
/sub cmd ::Host1 say Hello World!
```
<br>

**Selecting all Subservers that belong to one of multiple Hosts:**<br>
```
/sub cmd ::Host1, ::Host2, ::Host3 say Hello World!
```
<br>

**Selecting all Subservers:** *(Subservers must belong to a Host)*<br>
```
/sub cmd ::* say Hello World!
```
<br>

**Selecting all Subservers that the Host you are currently on provides for:**<br>
```
/sub cmd ::. say Hello World!
```
<br>

# Using Server Signs
**Exclusive To:** `SubServers.Client.Bukkit`<br>
**Permission:** `subservers.teleport`<br><br>

Server signs are magic blocks that allow players to start and/or join subservers of your choosing with a simple click. Even so, only the teleport permission is required for players to interact with the signs.<br><br>

## Managing Server Signs
**Permission:** `subservers.signs`<br><br>

An admin with the above permission can turn a regular old sign into a server sign by writing `[SubServers]` on the first line, and the name of a subserver on the second. In an instant, all four lines will be replaced by that which was globally configured in `lang.yml`. You can also do this for server groupings by prefixing the name with `:` or `::` as described in the [last section](https://github.com/ME1312/SubServers-2/wiki/Commands-and-Permissions#selecting-multiple-servers-using-groups).

At this point, you should think about securing the area if you haven't already. Signs are fragile things, so you should protect them using plugins that have been painstakingly built to serve that purpose. In other words, SubServers intentionally provides only the bare minimum in terms of block protection. <ins>Please do not file a bug report because someone broke your sign.</ins>

<br><br><br>