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
`/sub update <Subservers> [Version]`<br>
`Subservers` - Name of existing server(s)<br>
`Version` - Minecraft Version to update to (may be optional)<br><br>


# SubCreator Templates
SubCreator Templates are pre-made server folders with some special properties. To create a template, all you need to do is create a new folder inside the Templates directory and drop whatever files you need inside. On the SubCreator side of things, below is documentation on an optional file you can use to customize the installation.<br><br>

## /template.yml
This is a YAML file on the root folder, used to modify SubCreator's default configuration. This is its full contents:<br>
```yml
Template:
  Enabled: true
  Internal: false
  Display: 'Example'
  Icon: 'minecraft:redstone_torch'
  Build:
    Import:
    - OtherTemplate
    Replace:
    - '/myfile.yml'
    Replacements:
      'example': 'My Cool Variable!'
    Server-Type: 'CUSTOM'
    Use-Cache: true
    Install-Client: true
    Require-Version: false
    Can-Update: false
    Update-Files: false
    Update-Settings: false
    Executable: 'bash build.sh'
    Run-On-Finish: true
  Settings:
    Motd: 'Example Setting'
    Executable: 'java -jar myfile.jar'
```
`Template` **[Object]**: Settings container for this template. All of these values are optional unless otherwise specified. See [Configuration](https://github.com/ME1312/SubServers-2/wiki/Configuration) for more info on the value types and modifiers used here.<br>
&nbsp; &nbsp; `Enabled` **[Boolean]**: Set whether this template is enabled<br>
&nbsp; &nbsp; `Internal` **[Boolean]**: Mark this template for internal use only (for templates that should only be accessed through `Import`)<br>
&nbsp; &nbsp; `Display` **[String]**: Set the display name of this template<br>
&nbsp; &nbsp; `Icon` **[Item]**: Set the [item icon](https://github.com/ME1312/SubServers-2/wiki/Integrations#bukkit-item-naming) of this template<br>
&nbsp; &nbsp; `Build` **[Object]**: SubCreator build options<br>
&nbsp; &nbsp; &nbsp; &nbsp; `Import` **[Enum Value List]**: Import and run other templates by name<br>
&nbsp; &nbsp; &nbsp; &nbsp; `Replace` **[File Path List]**: Select files to replace variables in ([How?](https://github.com/ME1312/SubServers-2/wiki/SubCreator#file-selection-format))<br>
&nbsp; &nbsp; &nbsp; &nbsp; `Replacements` **[Object]**: Define custom variables for this build<br>
&nbsp; &nbsp; &nbsp; &nbsp; `Server-Type` **[Enum Value]**: Set which [ServerType](https://dev.me1312.net/jenkins/job/SubServers%20Platform/javadoc/SubServers.Bungee/net/ME1312/SubServers/Bungee/Host/SubCreator.ServerType.html) this template will build<br>
&nbsp; &nbsp; &nbsp; &nbsp; `Use-Cache` **[Boolean]**: Creates and forwards a valid cache directory to the build script<br>
&nbsp; &nbsp; &nbsp; &nbsp; `Install-Client` **[Boolean]**: Toggles whether SubServers.Client will be installed<br>
&nbsp; &nbsp; &nbsp; &nbsp; `Require-Version` **[Boolean]**: Switches the `[Version]` field from optional to required<br>
&nbsp; &nbsp; &nbsp; &nbsp; `Can-Update` **[Boolean]**: Signals that this template can update servers created by it<br>
&nbsp; &nbsp; &nbsp; &nbsp; `Update-Files` **[Boolean]**: Replaces files that differ from the template files<br>
&nbsp; &nbsp; &nbsp; &nbsp; `Update-Settings` **[Boolean]**: Replaces settings in `servers.yml` that differ from the template's settings<br>
&nbsp; &nbsp; &nbsp; &nbsp; `Executable` **[File Path/String]**: A command to execute or the path to a script to execute.<br>
&nbsp; &nbsp; &nbsp; &nbsp; `Run-On-Finish` **[Boolean]**: Whether this subserver will be started after SubCreator finishes<br>
&nbsp; &nbsp; `Settings` **[Object]**: Sets the default options for the subserver. Any setting from the `Servers` section of the [main configuration](https://github.com/ME1312/SubServers-2/wiki/Configuration#subserversserversyml-global-configuration) is valid here. Additionally, you can use variables for this object's strings using this format: `$variable$`.<br><br>

**Default Variables:**<br>
The following default variables are available for use in the `Settings` section, `Executable` build option, File replacements, and in your build script:<br>
 **->** `player`: The UUID of the player who created this server (empty for CONSOLE)<br>
  **->** `name`: The name of the new server<br>
 **->** `host`: The name of the host that was selected<br>
 **->** `template`: The name of the template being used<br>
 **->** `type`: The [ServerType](https://dev.me1312.net/jenkins/job/SubServers%20Platform/javadoc/SubServers.Bungee/net/ME1312/SubServers/Bungee/Host/SubCreator.ServerType.html) the template will create<br>
 **->** `version`: The minecraft version requested (may be empty)<br>
 **->** `address`: The bind address of the host<br>
 **->** `port`: The port number of the new server<br>

**Scripting Variables:**<br>
The following variables are also available for use in the `Executable` build option and your build script in addition to the system's own variables:<br>
 **->** `java`: The full path of the current java executable<br>
 **->** `mode`: The build mode requested (`CREATE`, `UPDATE`, or `SWITCH`)<br>
 **->** `sp_version`: The sponge build parsed by SubCreator (`FORGE` and `SPONGE` servers only)<br>
 **->** `mcf_version`: The forge build parsed by SubCreator (`FORGE` servers only)<br>
 **->** `cache`: The caching directory (only when `Use-Cache` is true)<br>
 **->** `source`: The template directory from which this server was copied<br><br>

## Using Variables in Other Files
As you may have seen in the previous section, it is possible for SubCreator to make replacements for variables in completely unrelated files included with your template. Here are some things to note:
* Aside from `/server.properties`, you have to opt-in a file to make replacements in it
* Variables in these files use this format: `SubServers::variable`<br><br>

### File Selection Format
That's great, you may be thinking to yourself, but how do you opt-in a file? Well, SubCreator uses the `Replace` build option and a format very similar to that of `.gitignore` files to accomplish this task.<br><br>

> `!`: Negate a previous inclusion statement<br>
> `%`: Select using a Regular Expression (Advanced)<br>
> `/`: Select a full file path, not just the end of one

Inclusion statement modifiers. Use these at the beginning of a statement to determine how its contents will be used when selecting files.<br><br>

> `\`: Used to escape a character with special meaning<br>
> `[A-Z]`: Used to select a single character in the specified range (RegEx style)<br>
> `?`: Used to select any single character, not including `/`<br>
> `*`: Used to select any number of characters, but not `/`<br>
> `**`: Used to select any number of characters, including `/`, at the start or end of a line

Special characters available for use in basic inclusion statements.<br><br>

**Examples:**<br>
```
/permissions.yml
```
Selects `permissions.yml` on the root folder only.<br><br>

```
config.yml
```
Selects all files named `config.yml`<br><br>

```
!/plugins/ProblemPlugin/config.yml
```
Deselects the specific `config.yml` that exists in `/plugins/ProblemPlugin/`<br><br>