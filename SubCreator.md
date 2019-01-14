SubCreator is the program that creates SubServers for you. This page goes over how to use it.

## Using SubCreator
SubCreator can setup a subserver for you in only 4 arguments.<br>
`/sub create <Name> <Host> <Template> <Version>`<br>
`Name` - Name of the new server<br>
`Host` - Host to create it on<br>
`Template` - Template to use<br>
`Version` - Minecraft Version to create<br>

### SubCreator Templates
SubCreator Templates are pre-made server folders with some special properties. To create a template, all you need to do is create a new folder inside the Templates directory and drop whatever files you need inside. On the SubCreator side of things, below are optional files you can use to customize the installation.<br><br>

__subservers.client__:<br>
This is an empty JSON file on the root folder, used to indicate that you would like SubServers.Client installed (for compatible server types only). It is filled with data on creation.<br><br>

__template.yml__:<br>
This is a YAML file on the root folder, used to modify SubCreator's default configuration. This is it's full contents:<br>
```
Template:
  Enabled: true
  Display: 'Example Template'
  Icon: 'minecraft:redstone_torch'
  Build:
    Import:
    - OtherTemplate
    Server-Type: 'Custom'
    Use-Cache: true
    Shell-Location: 'build.sh'
    Permission: '+x'
    Run-On-Finish: true
  Settings:
    Motd: 'Example Setting'
    Executable: 'java -jar myfile.jar'
```
All values are Optional. This is what each one does:<br>
`Enabled` - Whether the template will be available to use<br>
`Display` - Sets the display name of this Template<br>
`Icon` - Sets the Item Icon for various interfaces<br>
`Build` - Sets build options for SubCreator<br>
&nbsp;&nbsp;&nbsp;&nbsp;`Import` - Import other templates by name<br>
&nbsp;&nbsp;&nbsp;&nbsp;`Server-Type` - Sets the [ServerType](https://src.me1312.net/jenkins/job/SubServers%20Platform/javadoc/SubServers.Bungee/net/ME1312/SubServers/Bungee/Host/SubCreator.ServerType.html)<br>
&nbsp;&nbsp;&nbsp;&nbsp;`Use-Cache` - Creates and forwards a valid cache directory to the build script when true<br>
&nbsp;&nbsp;&nbsp;&nbsp;`Shell-Location` - File path for launching a build script<br>
&nbsp;&nbsp;&nbsp;&nbsp;`Permission` Permission to give that build script after copy (requires `Shell-Location`)<br>
&nbsp;&nbsp;&nbsp;&nbsp;`Run-On-Finish` - Sets if the SubServer will be started once SubCreator is finished<br>
`Settings` - Sets the server's default options once the SubCreator is finished. Additionally, this group's strings can use these variables: `$name$`, `$template$`, `$type$`, `$version$`, and `$port$`<br><br>

__build.sh__:<br>
This is an optional build script defined by `Shell-Location` in `template.yml`. This script uses bash as it's interpreter, even on windows. You can use the following environment variables available for server creation in addition to the system's own:<br>
`name` - The name of the server as requested by the user<br>
`template` - The name of the template being used<br>
`type` - The [ServerType](https://src.me1312.net/jenkins/job/SubServers%20Platform/javadoc/SubServers.Bungee/net/ME1312/SubServers/Bungee/Host/SubCreator.ServerType.html) this script is building<br>
`version` - The minecraft version as requested by the user<br>
`sp_version` - The sponge build version parsed by the creator (FORGE and SPONGE servers only)<br>
`mcf_version` - The forge build version parsed by the creator (FORGE servers only)<br>
`port` - The port number as requested by the user or the creator<br>
`cache` - The caching directory (only when requested in `template.yml`)<br><br>