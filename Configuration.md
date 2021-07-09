This page explains how to configure the SubServers 2 Add-ons. This page will remain updated to the latest snapshot version. Options are all assumed to be required unless otherwise noted.<br>

> **Topics on This Page:**<br>
> [SubServers.Bungee](https://github.com/ME1312/SubServers-2/wiki/Configuration#SubServersBungee)<br>
> [SubServers.Host](https://github.com/ME1312/SubServers-2/wiki/Configuration#SubServersHost)<br>
> [SubServers.Sync](https://github.com/ME1312/SubServers-2/wiki/Configuration#SubServersSync)<br>
> [SubServers.Client](https://github.com/ME1312/SubServers-2/wiki/Configuration#SubServersClient)<br>

### Value Types
The text in square brackets represents the type of value expected. The word `List` defines a list of values of the type before the word. When multiple are specified, you may chose whichever one is the most convenient. The following value types are used on this page:<br>
`Address` - A String containing an IPv4 address (`'127.0.0.1'`)<br>
`Address Mask` - A String containing an IPv4 address and Subnet mask (`'192.168.0.0/16'`)<br>
`Boolean` - A value which can only be `true` or `false`<br>
`Colored String` - A String that parses color codes (`'&b&lHello There!'`)<br>
`Enum Value` - A String value that matches one from a predefined set<br>
`File Path` - A String value representing a file path. Relative paths begin from the working directory unless otherwise specified.<br>
`Item` - A String that represents an item in-game (`'1:6'`, `'minecraft:polished_andesite'`)<br>
`Integer` - A number value<br>
`Integer Range` - Two Integers representing any number between them (`25500-25559`)<br>
`Object` - A group containing other settings<br>
`Socket Address` - A String containing an IPv4 address and port number (`'127.0.0.1:25565'`)<br>
`String` - A text value (`'Hello There!'`)<br>
`Version` - A String that accepts version formatting (`'2.13a/pr4'`)<br>

### Value Modifiers
The text in parenthesis is the modifier of the value. The following modifiers are used on this page:<br>
`System` - The system set this value, so it is not recommended for you to change it<br>
`Required` - The value is required for SubServers to function normally<br>
`Optional` - The value is not required for SubServers to function normally<br>
`<Platform> Only` - The value is only required to be correct on a specific platform. All other platforms can safely ignore this value.<br>
<br>
## SubServers.Bungee
### [/config.yml](https://github.com/ME1312/SubServers-2/blob/master/SubServers.Bungee/src/net/ME1312/SubServers/Bungee/Library/Files/bungee.yml) (Bungee Configuration)
This is the main configuration file for BungeeCord itself. For values not added or modified by SubServers, please refer to the [BungeeCord configuration documentation.](https://www.spigotmc.org/wiki/bungeecord-configuration-guide/)
```yml
servers:
  Lobby:
    display: 'TheHub'
    group:
    - 'ExampleGroup'
    motd: '&1Just another BungeeCord - Forced Host'
    address: localhost:25565
    restricted: false
    hidden: false
    extra: {}
```
`servers` **[Object]**: Settings for each Server. It is required that you have at least one server defined here for BungeeCord to start. Note that servers defined here may be overridden by SubServers with the same name. When this happens, the configuration options for the SubServer will overwrite the options saved here; making the content of these values redundant.<br>
&nbsp; &nbsp; `<Server Name>` **[Object]**: The name of this group of settings is the name of your server<br>
&nbsp; &nbsp; &nbsp; &nbsp; `display` **[String]** (Optional): Set the display name for the server<br>
&nbsp; &nbsp; &nbsp; &nbsp; `group` **[String List]** (Optional): Set what groups the server is in (Creates new groups if needed)<br>
&nbsp; &nbsp; &nbsp; &nbsp; `motd` **[Colored String]**: Set the MOTD of the server<br>
&nbsp; &nbsp; &nbsp; &nbsp; `address` **[Socket Address]**: Tell BungeeCord how to connect to the server<br>
&nbsp; &nbsp; &nbsp; &nbsp; `restricted` **[Boolean]**: Require players to have a permission to be able join the server<br>
&nbsp; &nbsp; &nbsp; &nbsp; `hidden` **[Boolean]** (Optional): Hide the server from server list commands like `/server`<br>
&nbsp; &nbsp; &nbsp; &nbsp; `extra` **[Object]** (Optional): A key/value store of data that plugins can make use of<br>
<br>
### /SubServers/config.yml (Global Configuration)
This is the main configuration file for the SubServers platform. Other add-ons use settings in this configuration in addition to their own to work properly.
```yml
Settings:
  Version: '00w00a'
  Strict-Server-Linking: true
  Disabled-Overrides:
  - '/server'
  Smart-Fallback:
    Enabled: true
    Fallback: true
    Reconnect: false
    DNS-Forward: false
  UPnP:
    Forward-Proxy: true
    Forward-SubData: false
    Forward-Servers: false
  SubData:
    Address: '0.0.0.0:4391'
    Password: 'default'
    Encryption: 'RSA/AES'
    Whitelist:
    - '127.0.0.1'
    - '192.168.0.128/25'
    - '192.168.1.0/24'
```
`Settings` **[Object]**: Settings for the SubServers.Bungee add-on<br>
&nbsp; &nbsp; `Version` **[Version]** (System): Configuration version<br>
&nbsp; &nbsp; `Strict-Server-Linking` **[Boolean]**: Keeps servers from creating new connection definitions during server linking<br>
&nbsp; &nbsp; `Disabled-Overrides` **[String List]**: Disables certain features that SubServers overrides by name. Valid values:<br>
&nbsp; &nbsp; &nbsp; &nbsp; **->** `/server`: SubServers' version of `/server`<br>
&nbsp; &nbsp; &nbsp; &nbsp; **->** `/glist`: SubServers' version of `/glist`<br>
&nbsp; &nbsp; `Smart-Fallback` **[Object]**: Settings for the smarter, confidence-based server fallback system<br>
&nbsp; &nbsp; &nbsp; &nbsp; `Enabled` **[Boolean]**: Enables Smart-Fallback for when you join initially<br>
&nbsp; &nbsp; &nbsp; &nbsp; `Fallback` **[Boolean]**: Reroutes you to a fallback server when the server you're on goes down<br>
&nbsp; &nbsp; &nbsp; &nbsp; `Reconnect` **[Boolean]**: Saves the server you were last on (Requires the `reconnect_yaml` module)<br>
&nbsp; &nbsp; &nbsp; &nbsp; `DNS-Forward` **[Boolean]**: Routes you based on the address that was entered (`pvp.me1312.net` -> `PvP`)<br>
&nbsp; &nbsp; `UPnP` **[Object]**: Automatic Port Forwarding Options<br>
&nbsp; &nbsp; &nbsp; &nbsp; `Forward-Proxy` **[Boolean]**: Whether or not to forward the proxy's listeners<br>
&nbsp; &nbsp; &nbsp; &nbsp; `Forward-SubData` **[Boolean]**: Whether or not to forward SubData<br>
&nbsp; &nbsp; &nbsp; &nbsp; `Forward-Servers` **[Boolean]**: Whether or not to forward the SubServers<br>
&nbsp; &nbsp; `SubData` **[Object]**: Settings for the SubData Server<br>
&nbsp; &nbsp; &nbsp; &nbsp; `Address` **[Socket Address]**: Address for SubData to listen on (`0.0.0.0` for all addresses)<br>
&nbsp; &nbsp; &nbsp; &nbsp; `Password` **[String]** (Optional): Password for incoming AES connections<br>
&nbsp; &nbsp; &nbsp; &nbsp; `Encryption` **[Enum Value]**: Set which cipher to use for encrypting SubData. Valid values include, but are not limited to:<br>
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; **->** `NONE`: Disables encryption<br>
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; **->** `AES`: An alias for AES-128<br>
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; **->** `AES-128`<br>
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; **->** `AES-192`<br>
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; **->** `AES-256`<br>
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; **->** `RSA/AES`: An alias for RSA-2048/AES-128<br>
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; **->** `RSA-2048/AES-128`<br>
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; **->** `RSA-3072/AES-192`<br>
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; **->** `RSA-4096/AES-256`<br>
&nbsp; &nbsp; &nbsp; &nbsp; `Whitelist` **[Address Mask List]**: Whitelist addresses SubServers doesn't know about. You can use simple addresses or you can select groups of addresses using CIDR notation.<br>
<br>
```yml
Hosts:
  '~':
    Enabled: true
    Display: 'Default'
    Driver: 'VIRTUAL'
    Address: '127.0.0.1'
    Port-Range: 25500-25559
    Directory: './SubServers/Servers'
    Git-Bash: '%ProgramFiles%\Git'
    Log-Creator: true
    Extra: {}
```
`Hosts` **[Object]**: Settings for each Host<br>
&nbsp; &nbsp; `<Host Name>` **[Object]**: The name of this group of settings is the name of the host<br>
&nbsp; &nbsp; &nbsp; &nbsp; `Enabled` **[Boolean]**: Whether this host is enabled<br>
&nbsp; &nbsp; &nbsp; &nbsp; `Display` **[String]** (Optional): Set the display name for of host<br>
&nbsp; &nbsp; &nbsp; &nbsp; `Driver` **[Enum Value]**: Set which driver this host should use. Valid values include, but are not limited to:<br>
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; **->** `VIRTUAL`: For hosting servers from the same machine<br>
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; **->** `NETWORK`: For use with SubServers.Host<br>
&nbsp; &nbsp; &nbsp; &nbsp; `Address` **[Address]**: The address of this host. All subservers on this host will use this address.<br>
&nbsp; &nbsp; &nbsp; &nbsp; `Port-Range` **[Integer Range]**: A range of ports to be auto selected from when no port number is supplied to SubCreator<br>
&nbsp; &nbsp; &nbsp; &nbsp; `Directory` **[File Path]**: Path to where the servers will be saved on the machine<br>
&nbsp; &nbsp; &nbsp; &nbsp; `Git-Bash` **[File Path]** (Windows Only): Path to the install location of Git Bash. This value can include system variables.<br>
&nbsp; &nbsp; &nbsp; &nbsp; `Log-Creator` **[Boolean]**: Whether SubCreator should log the output of it's scripts to console<br>
&nbsp; &nbsp; &nbsp; &nbsp; `Extra` **[Object]** (Optional): A key/value store of data that plugins can make use of<br>
<br>
### /SubServers/servers.yml (Global Configuration)
This is the configuration file that defines the SubServers themselves. Other add-ons use settings in this configuration in addition to their own to work properly.
```yml
Settings:
  Version: '00w00a'
  Run-On-Launch-Timeout: 15
Servers:
  'Example':
    Enabled: false
    Display: 'MyCoolServer'
    Host: '~'
    Template: 'Vanilla'
    Group:
    - 'ExampleGroup'
    Port: 25567
    Motd: '&aThis is a SubServer'
    Log: true
    Directory: './Example'
    Executable: 'java -Djline.terminal=jline.UnsupportedTerminal -jar Spigot.jar'
    Stop-Command: 'stop'
    Stop-Action: 'NONE'
    Run-On-Launch: false
    Restricted: false
    Incompatible:
    - 'OtherServer'
    Hidden: false
    Extra: {}
```
`Settings` **[Object]**: Settings for the SubServers.Bungee add-on<br>
&nbsp; &nbsp; `Version` **[Version]** (System): Configuration version<br>
&nbsp; &nbsp; `Run-On-Launch-Timeout` **[Integer]** (Optional): The amount of seconds the auto-starter should wait for a SubData connection from a subserver before moving on to the next one<br>
`Servers` **[Object]**: Settings for each SubServer<br>
&nbsp; &nbsp; `<Server Name>` **[String]**: The name of this group of settings is the name of your subserver<br>
&nbsp; &nbsp; &nbsp; &nbsp; `Enabled` **[Boolean]**: Whether this subserver is enabled<br>
&nbsp; &nbsp; &nbsp; &nbsp; `Display` **[String]** (Optional): Set the display name of this subserver<br>
&nbsp; &nbsp; &nbsp; &nbsp; `Host` **[Enum Value]**: Set which host this subserver belongs to<br>
&nbsp; &nbsp; &nbsp; &nbsp; `Template` **[Enum Value]** (Optional): Set which template created this subserver<br>
&nbsp; &nbsp; &nbsp; &nbsp; `Group` **[String List]** (Optional): Set what groups the subserver is in (Creates new groups when needed)<br>
&nbsp; &nbsp; &nbsp; &nbsp; `Port` **[Integer]**: Set the port number to connect to this subserver with<br>
&nbsp; &nbsp; &nbsp; &nbsp; `Motd` **[Colored String]**: Set the MOTD of the subserver<br>
&nbsp; &nbsp; &nbsp; &nbsp; `Log` **[Boolean]**: Whether this subserver should log to console<br>
&nbsp; &nbsp; &nbsp; &nbsp; `Directory` **[File Path]**: The path to the server directory relative to the path set by the host<br>
&nbsp; &nbsp; &nbsp; &nbsp; `Executable` **[File Path/String]**: A command to execute or the path to a script to execute relative to the directory set above. This value can use the following variables in addition to the system's own:<br>
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; **->** `java`: The full path of the current java executable<br>
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; **->** `name`: The name of the server<br>
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; **->** `host`: The host this server belongs to<br>
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; **->** `address`: The bind address of the host<br>
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; **->** `port`: The port number of the server<br>
&nbsp; &nbsp; &nbsp; &nbsp; `Stop-Command` **[String]**: A command that will shutdown the server program<br>
&nbsp; &nbsp; &nbsp; &nbsp; `Stop-Action` **[Enum Value]**: Set what should happen after the server stops. Valid values:<br>
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; **->** `NONE`: Do nothing on stop<br>
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; **->** `RESTART`: Restart if it stopped unexpectedly<br>
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; **->** `REMOVE_SERVER`: Remove the server from memory on stop<br>
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; **->** `RECYCLE_SERVER`: Move the server files to 'Recently Deleted' on stop<br>
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; **->** `DELETE_SERVER`: Delete the server files on stop<br>
&nbsp; &nbsp; &nbsp; &nbsp; `Run-On-Launch` **[Boolean]**: Whether this subserver will start as soon as it's loaded<br>
&nbsp; &nbsp; &nbsp; &nbsp; `Restricted` **[Boolean]**: Require players to have a permission to be able join the subserver<br>
&nbsp; &nbsp; &nbsp; &nbsp; `Incompatible` **[Enum Value List]** (Optional): List of subservers that cannot be run at the same time as this one<br>
&nbsp; &nbsp; &nbsp; &nbsp; `Hidden` **[Boolean]** (Optional): Hide the server from subserver list commands like `/server`<br>
&nbsp; &nbsp; &nbsp; &nbsp; `Extra` **[Object]** (Optional): A key/value store of data that plugins can make use of<br>
<br>
### /SubServers/lang.yml (Global Language File)
This a language file containing all messages that are visible to players. It is updated quite frequently and is pretty self explanatory in it's structure. Everything in the `Lang` object is a Colored String that you may change as needed.<br>
<br>
### [/SubServers/Templates/&lt;Template Name&gt;/template.yml](https://github.com/ME1312/SubServers-2/wiki/SubCreator#subcreator-templates)
SubCreator Templates have their own directory structure and template configurations. This is covered in-depth on the [SubCreator page.](https://github.com/ME1312/SubServers-2/wiki/SubCreator#subcreator-templates)<br>
<br>
## SubServers.Host
### /config.yml
```yml
Settings:
  Version: '00w00a'
  Console-Log: true
  Network-Log: true
  Download-Templates: true
  Server-Bind: '127.0.0.1'
  UPnP:
    Forward-Servers: false
  SubData:
    Name: 'ExampleHost'
    Address: '127.0.0.1:4391'
    Password: 'default'
```
`Settings` **[Object]**: Settings for the SubServers.Host add-on<br>
&nbsp; &nbsp; `Version` **[Version]** (System): Configuration version<br>
&nbsp; &nbsp; `Console-Log` **[Boolean]**: Whether SubCreator/SubServers should log to the console<br>
&nbsp; &nbsp; `Network-Log` **[Boolean]**: Whether SubCreator/SubServers should send log messages to SubServers.Bungee over the network.<br>
&nbsp; &nbsp; `Download-Templates` **[Boolean]**: Whether SubCreator should download templates from SubServers.Bungee over the network.<br>
&nbsp; &nbsp; `Server-Bind` **[Address]**: Local address for servers created by SubCreator to bind to<br>
&nbsp; &nbsp; `UPnP` **[Object]**: Automatic Port Forwarding Options<br>
&nbsp; &nbsp; &nbsp; &nbsp; `Forward-Servers` **[Boolean]**: Whether or not to forward the SubServers<br>
&nbsp; &nbsp; `SubData` **[Object]**: Settings to connect to SubData with<br>
&nbsp; &nbsp; &nbsp; &nbsp; `Name` **[Enum Value]**: The name of the Host as defined in the global configuration. Additionally, the host specified needs to be equipped with a driver that can handle a SubData connection.<br>
&nbsp; &nbsp; &nbsp; &nbsp; `Address` **[Socket Address]**: The address to connect to the SubData Server with<br>
&nbsp; &nbsp; &nbsp; &nbsp; `Password` **[String]** (Optional): The password to login with AES<br>
<br>
## SubServers.Sync
### /SubServers/sync.yml
```yml
Settings:
  Version: '00w00a'
  Disabled-Overrides:
  - '/server'
  Smart-Fallback:
    Enabled: true
    Fallback: true
    Reconnect: false
    DNS-Forward: false
  UPnP:
    Forward-Proxy: true
  SubData:
    Name: 'ExampleProxy'
    Address: '127.0.0.1:4391'
    Password: 'default'
```
`Settings` **[Object]**: Settings for the SubServers.Sync add-on<br>
&nbsp; &nbsp; `Version` **[Version]** (System): Configuration version<br>
&nbsp; &nbsp; `Disabled-Overrides` **[String List]**: Disables certain features that SubServers overrides by name. Valid values:<br>
&nbsp; &nbsp; &nbsp; &nbsp; **->** `/server`: SubServers' version of `/server`<br>
&nbsp; &nbsp; &nbsp; &nbsp; **->** `/glist`: SubServers' version of `/glist`<br>
&nbsp; &nbsp; `Smart-Fallback` **[Object]**: Settings for the smarter, confidence-based server fallback system<br>
&nbsp; &nbsp; &nbsp; &nbsp; `Enabled` **[Boolean]**: Enables Smart-Fallback for when you join initially<br>
&nbsp; &nbsp; &nbsp; &nbsp; `Fallback` **[Boolean]**: Reroutes you to a fallback server when the server you're on goes down<br>
&nbsp; &nbsp; &nbsp; &nbsp; `Reconnect` **[Boolean]**: Saves the server you were last on (Requires the `reconnect_yaml` module)<br>
&nbsp; &nbsp; &nbsp; &nbsp; `DNS-Forward` **[Boolean]**: Routes you based on the address that was entered (`pvp.me1312.net` -> `PvP`)<br>
&nbsp; &nbsp; `UPnP` **[Object]**: Automatic Port Forwarding Options<br>
&nbsp; &nbsp; &nbsp; &nbsp; `Forward-Proxy` **[Boolean]**: Whether or not to forward the proxy's listeners<br>
&nbsp; &nbsp; `SubData` **[Object]**: Settings to connect to SubData with<br>
&nbsp; &nbsp; &nbsp; &nbsp; `Name` **[String]** (Optional): The name that this proxy will be registered with. If this value is not present it will use a randomly generated UUID.<br>
&nbsp; &nbsp; &nbsp; &nbsp; `Address` **[Socket Address]**: The address to connect to the SubData Server with<br>
&nbsp; &nbsp; &nbsp; &nbsp; `Password` **[String]** (Optional): The password to login with AES<br>
<br>
```yml
Sync:
  Disabled-Commands: false
  Forced-Hosts: true
  Motd: false
  Player-Limit: false
  Server-Priorities: true
```
`Sync` **[Object]** (Optional): Additional options to be synced from SubServers.Bungee<br>
&nbsp; &nbsp; `Disabled-Commands` **[Boolean]**: Sync `disabled_commands` (BungeeCord)<br>
&nbsp; &nbsp; `Forced-Hosts` **[Boolean]**: Sync `forced_hosts` (BungeeCord)<br>
&nbsp; &nbsp; `Motd` **[Boolean]**: Sync `motd` (BungeeCord)<br>
&nbsp; &nbsp; `Player-Limit` **[Boolean]**: Sync `player_limit` and `max_players` (BungeeCord)<br>
&nbsp; &nbsp; `Server-Priorities` **[Boolean]**: Sync `priorities` (BungeeCord)<br>
<br>
## SubServers.Client
### &lt;Plugin Directory&gt;/config.yml
This configuration remains the same on all server platforms for ease of use.
```yml
Settings:
  Version: '00w00a'
  API-Only-Mode: false
  Allow-Deletion: false
  Show-Addresses: false
  Use-Title-Messages: true
  PlaceholderAPI-Ready: false
  PlaceholderAPI-Cache-Interval: 300
  Connect-Address: '192.168.1.34'
  SubData:
    Name: 'Example'
    Address: '127.0.0.1:4391'
    Password: 'default'
```
`Settings` **[Object]**: Settings for the SubServers.Client plugin<br>
&nbsp; &nbsp; `Version` **[Version]** (System): Configuration version<br>
&nbsp; &nbsp; `API-Only-Mode` **[Boolean]**: Whether the interface and commands will be available (toggles API-only mode)<br>
&nbsp; &nbsp; `Allow-Deletion` **[Boolean]**: Enables the `/sub delete` command on this server<br>
&nbsp; &nbsp; `Show-Addresses` **[Boolean]**: Toggle server addresses' visibility in the interface<br>
&nbsp; &nbsp; `Use-Title-Messages` **[Boolean]**: Toggle the use of title messages in the interface<br>
&nbsp; &nbsp; `PlaceholderAPI-Ready` **[Boolean]**: Starts caching for PAPI immediately instead of waiting for a placeholder to be used<br>
&nbsp; &nbsp; `PlaceholderAPI-Cache-Interval` **[Integer]** (Optional): Adjusts how quickly PAPI refreshes this cache (in seconds)<br>
&nbsp; &nbsp; `Connect-Address` **[Address]** (Optional): The address with which proxies will route players to connect to this server<br>
&nbsp; &nbsp; `SubData` **[Object]**: Settings to connect to SubData with<br>
&nbsp; &nbsp; &nbsp; &nbsp; `Name` **[Enum Value]** (Optional): The name of the Server as defined in the global or bungee configuration. When this value is not present the server will try to guess which server this connection belongs to using it's address and port number. If this fails, this value becomes required.<br>
&nbsp; &nbsp; &nbsp; &nbsp; `Address` **[Socket Address]**: The address to connect to the SubData Server with<br>
&nbsp; &nbsp; &nbsp; &nbsp; `Password` **[String]** (Optional): The password to login with AES<br>