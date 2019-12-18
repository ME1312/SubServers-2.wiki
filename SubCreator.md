SubCreator is the program that creates SubServers for you. This page goes over how to use it.

## Using SubCreator
**SubCreator can create a subserver for you in 3-5 arguments:**<br>
`/sub create <Name> <Host> <Template> [Version] [Port]`<br>
`Name` - Name of the new server<br>
`Host` - Host to create it on<br>
`Template` - Template to use<br>
`Version` - Minecraft Version to create (may be optional)<br>
`Port` - Port number to use (optional)<br><br>

*If your template can provide it,*<br>
**SubCreator can update a subserver for you in 1-2 arguments:**<br>
`/sub update <SubServer> [Version]`<br>
`SubServer` - Name of an existing server<br>
`Version` - Minecraft Version to update to (may be optional)<br><br>


### SubCreator Templates
SubCreator Templates are pre-made server folders with some special properties. To create a template, all you need to do is create a new folder inside the Templates directory and drop whatever files you need inside. On the SubCreator side of things, below are optional files you can use to customize the installation.<br><br>

__subservers.client__:<br>
This is an empty JSON file on the root folder, used to indicate that you would like SubServers.Client installed (for compatible server types only). It is filled with data on creation.<br><br>

__template.yml__:<br>
This is a YAML file on the root folder, used to modify SubCreator's default configuration. This is it's full contents:<br>
```
Template:
  Enabled: true
  Display: 'Example'
  Icon: 'minecraft:redstone_torch'
  Build:
    Import:
    - OtherTemplate
    Server-Type: 'CUSTOM'
    Use-Cache: true
    Require-Version: false
    Can-Update: false
    Executable: 'bash build.sh'
    Run-On-Finish: true
  Settings:
    Motd: 'Example Setting'
    Executable: 'java -jar myfile.jar'
```
`Template` **[Object]**: Settings container for this template. All of these values are optional unless otherwise specified. See the [Configuration](https://github.com/ME1312/SubServers-2/wiki/Configuration) for more info on the value types and modifiers used here.<br>
&nbsp; &nbsp; `Enabled` **[Boolean]**: Whether this template is enabled<br>
&nbsp; &nbsp; `Display` **[String]**: Set the display name of this template<br>
&nbsp; &nbsp; `Icon` **[Item]**: Set the item icon of this template<br>
&nbsp; &nbsp; `Build` **[Object]**: SubCreator build options<br>
&nbsp; &nbsp; &nbsp; &nbsp; `Import` **[Enum Value List]**: Import and run other templates by name<br>
&nbsp; &nbsp; &nbsp; &nbsp; `Server-Type` **[Enum Value]**: Set which [ServerType](https://dev.me1312.net/jenkins/job/SubServers%20Platform/javadoc/SubServers.Bungee/net/ME1312/SubServers/Bungee/Host/SubCreator.ServerType.html) this template will build<br>
&nbsp; &nbsp; &nbsp; &nbsp; `Use-Cache` **[Boolean]**: Creates and forwards a valid cache directory to the script when true<br>
&nbsp; &nbsp; &nbsp; &nbsp; `Require-Version` **[Boolean]**: Switches the `[Version]` field from optional to required<br>
&nbsp; &nbsp; &nbsp; &nbsp; `Can-Update` **[Boolean]**: Signals that this template can update servers created by it<br>
&nbsp; &nbsp; &nbsp; &nbsp; `Executable` **[File Path/String]**: A command to execute or the path to a script to execute relative to the directory set above. This value can use the following variables in addition to the system's own:<br>
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; **->** `java`: The full path of the current java executable<br>
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; **->** `mode`: The build mode requested (`CREATE` or `UPDATE`)<br>
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; **->** `name`: The name of the new server<br>
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; **->** `host`: The name of the host that was selected<br>
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; **->** `template`: The name of the template being used<br>
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; **->** `type`: The [ServerType](https://dev.me1312.net/jenkins/job/SubServers%20Platform/javadoc/SubServers.Bungee/net/ME1312/SubServers/Bungee/Host/SubCreator.ServerType.html) the template will create<br>
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; **->** `version`: The minecraft version requested (may be empty)<br>
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; **->** `sp_version`: The sponge build parsed by SubCreator (`FORGE` and `SPONGE` servers only)<br>
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; **->** `mcf_version`: The forge build parsed by SubCreator (`FORGE` servers only)<br>
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; **->** `address`: The bind address of the host<br>
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; **->** `port`: The port number of the new server<br>
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; **->** `cache`: The caching directory (only when `Use-Cache` is true)<br>
&nbsp; &nbsp; &nbsp; &nbsp; `Run-On-Finish` **[Boolean]**: Whether this subserver will be started after SubCreator finishes<br>
&nbsp; &nbsp; `Settings` **[Object]**: Sets the default options for the subserver. Any setting from the `Servers` section of the [main configuration](https://github.com/ME1312/SubServers-2/wiki/Configuration#subserversserversyml-global-configuration) is valid here. Additionally, String values in this object can use the following variables:<br>
&nbsp; &nbsp; &nbsp; &nbsp; **->** `$name$`: The name of the new server<br>
&nbsp; &nbsp; &nbsp; &nbsp; **->** `$template$`: The name of the template that was used<br>
&nbsp; &nbsp; &nbsp; &nbsp; **->** `$type$`: The [ServerType](https://dev.me1312.net/jenkins/job/SubServers%20Platform/javadoc/SubServers.Bungee/net/ME1312/SubServers/Bungee/Host/SubCreator.ServerType.html) the template will create) the template created<br>
&nbsp; &nbsp; &nbsp; &nbsp; **->** `$version$`: The minecraft version requested<br>
&nbsp; &nbsp; &nbsp; &nbsp; **->** `$address$`: The bind address of the host<br>
&nbsp; &nbsp; &nbsp; &nbsp; **->** `$port$`: The port number of the new server<br>
<br>