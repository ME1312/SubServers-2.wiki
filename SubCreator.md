This page goes over the capabilities of SubCreator, and how you can create SubServers without it.

## Using SubCreator
SubCreator can setup a subserver for you in only 4 arguments.<br>
`/sub create <Name> <Host> <Template> <Version>`<br>
`Name` - Name of the new server<br>
`Host` - Host to create it on<br>
`Template` - Template to use<br>
`Version` - Minecraft Version to create<br>

### SubCreator Templates
SubCreator Templates are just pre-made server folders with some special properties. These properties are explained here.<br><br>

__subservers.client__: (optional)<br>
This is an empty JSON file on the root folder, used to indicate that you would like SubServers.Client installed. It is filled with data on creation.<br><br>

__template.yml__: (optional)<br>
This is a YAML file on the root folder, used to modify SubCreator's default configuration. This is it's full contents:<br>
```
Template:
  Enabled: true
  Icon: 'redstone_torch_on'
  Build:
    Server-Type: 'Vanilla'
    Shell-Location: 'build.sh'
    Permission: '+x'
  Settings:
    Motd: 'Example Setting'
```
All values are Optional. This is what each one does:<br>
`Enabled` - If the template will be available to use<br>
`Display` - Sets the Display Name of this Template<br>
`Icon` - Sets the Item Icon for various interfaces<br>
`Build` - Sets the Build Options if you want to launch a build script<br>
`Settings` - Sets the server's default options once the SubCreator is finished. Additionally, in this group's strings can use these variables: `$name$`, `$template$`, `$type$`, `$version$`, and `$port$`<br><br>