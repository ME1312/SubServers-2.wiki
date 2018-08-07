SubAPI is the way to access the server manager through custom plugins. This page goes over how get started using it.

### SubAPI via Maven
You may want to use Maven to handle the SubAPI dependency for you. If so, here's the code you need to make it happen.
```
<repositories>
    <repository>
        <id>ME1312.net</id>
        <url>https://src.ME1312.net/maven</url>
    </repository>
</repositories>
<dependencies>
    <dependency>
        <groupId>net.ME1312.SubServers</groupId>
        <artifactId>SubServers.Bungee</artifactId>
        <version>00w00a</version>
    </dependency>
</dependencies>
```
`artifactId` can be replaced with any of the SubData editions you see on this page.<br>
`version` can be replaced with the [build version](https://src.me1312.net/jenkins/job/SubServers%20Platform/) of your choice.
<br>
[![](https://img.shields.io/badge/dynamic/xml.svg?label=latest%20build&url=https%3A%2F%2Fsrc.me1312.net%2Fmaven%2Fnet%2FME1312%2FSubServers%2FSubServers.Bungee%2Fmaven-metadata.xml&query=%2F%2Fversioning%2Frelease&colorB=blue)](https://src.me1312.net/jenkins/job/SubServers%20Platform/)<br>

### Using SubAPI as a Soft Dependancy
A "Soft Dependancy" is where your plugin will use SubServers, but it is not required for your plugin to function properly.

First, Make a method to see if SubServers v2.11.2a+ is available using reflection:
```
public boolean isSubServers2() {
    try {
        net.ME1312.SubServers.Bungee.SubAPI api = net.ME1312.SubServers.Bungee.SubAPI.class.cast(net.ME1312.SubServers.Bungee.SubAPI.class.getMethod("getInstance").invoke(null));
        if (api.getWrapperVersion().compareTo(net.ME1312.SubServers.Bungee.Library.Version.Version.class.getConstructor(String.class).newInstance("2.11.2a")) >= 0) {
            return true;
        } else {
            return false;
        }
    } catch (Throwable e) {
        return false;
    }
}
```
So what happens here is:<br>
1. If there is any sort of error getting these classes, return false.<br>
2. If the SubServers Version is less than 2.11.2a, return false.<br>
3. Otherwise, your good to go (returns true)<br><br>

__Pro-Tips for using SubServers as a Soft-Dependancy:__
* Make sure SubServers is available using the above method before accessing SubServers classes
* Never use imports for classes starting with "net.ME1312"<br>`new Version(1);` is now `new net.ME1312.SubServers.Bungee.Library.Version.Version(1);`<br>`SubAPI.getInstance();` is now `net.ME1312.SubServers.Bungee.SubAPI.getInstance();`

## SubServers.Bungee
This will show how to use SubAPI for SubServers.Bungee. For more detailed information visit this page:<br>
[https://src.me1312.net/jenkins/job/SubServers Platform/javadoc/SubServers.Bungee/](https://src.me1312.net/jenkins/job/SubServers%20Platform/javadoc/SubServers.Bungee/)

### Using SubAPI for Bungee
Most of SubAPI can be accessed using this simple method `SubAPI.getInstance()`, however there's a bit more to it than just that. SubServers.Bungee works by extending BungeeCord classes to add more functionality, and overriding the methods to serve the extended classes. Knowing this, you can use it to your advantage.

__SubAPI Status Listener:__<br>
If you need to listen to the status of SubAPI, you can do so like this:
```
@Override
public void onEnable() {
    SubAPI.getInstance().addListener(this::subEnable, this::subDisable);
}
public void subEnable() {
    // SubAPI has now ready to be called
}
public void subDisable() {
    // SubAPI is about to be disabled
}
```

__Bungee ServerInfo:__<br>
Just about any time you get a ServerInfo variable you can parse it to the SubServers equivalent if it exists.
```
Server server = (serverinfo instanceof Server)?(Server)serverinfo:null;
// This will get you the SubServers wrapped version of a server if that server has been registered within SubServers

SubServer subserver = (serverinfo instanceof SubServer)?(SubServer)serverinfo:null;
// This will get you the server as a SubServer if it was registered as a SubServer in the first place
```

## SubServers.Sync & SubServers.Client
This will show how to use SubAPI for SubServers.Sync and SubServers.Client since they are extremely similar in that regard. For more detailed information visit the page for your platform:<br>
[https://src.me1312.net/jenkins/job/SubServers Platform/javadoc/SubServers.Sync/](https://src.me1312.net/jenkins/job/SubServers%20Platform/javadoc/SubServers.Sync/)<br>
[https://src.me1312.net/jenkins/job/SubServers Platform/javadoc/SubServers.Client.Bukkit/](https://src.me1312.net/jenkins/job/SubServers%20Platform/javadoc/SubServers.Client.Bukkit/)<br>
[https://src.me1312.net/jenkins/job/SubServers Platform/javadoc/SubServers.Client.Sponge/](https://src.me1312.net/jenkins/job/SubServers%20Platform/javadoc/SubServers.Client.Sponge/)

### Using SubAPI for SubServers.Sync/SubServers.Client
Like SubServers.Bungee, SubAPI methods can be accessed using the method `SubAPI.getInstance()`, however here most of the API is SubData packet based. This means you will have to create your own packets, or use the ones provided to you in the `Network.Packet` package. For more info on SubData [click here](https://github.com/ME1312/SubServers-2/wiki/SubData), to see what the JSON responses are for packets, [click here](https://github.com/ME1312/SubServers-2/tree/master/SubServers.Bungee/src/net/ME1312/SubServers/Bungee/Network/Packet).

## SubServers.Host
This will show how to use SubAPI for SubServers.Host. For more detailed information visit this page:<br>
[https://src.me1312.net/jenkins/job/SubServers Platform/javadoc/SubServers.Host/](https://src.me1312.net/jenkins/job/SubServers%20Platform/javadoc/SubServers.Host/)

### Creating your plugin
To use SubAPI here, you must create a SubPlugin. This section will detail how this is done, step by step.

__package.xml:__<br>
On the root of your jar you must have a file named package.xml or SubAPI won't be able to find your plugin. You can specify multiple main classes by adding multiple `<class>` elements.
```
<package>
    <class>path.to.your.main.plugin.class</class>
</package>
```

__Plugin Main Class:__<br>
Moving on, now you have to create a main class. This class will be added as a Listener automatically.
```
import net.ME1312.SubServers.Host.API.Event.SubDisableEvent;
import net.ME1312.SubServers.Host.API.Event.SubEnableEvent;
import net.ME1312.SubServers.Host.API.SubPlugin;
import net.ME1312.SubServers.Host.Library.Event.EventHandler;

@SubPlugin(name = "ExamplePlugin", version = "1.0a", authors = "ME1312")
public class ExamplePlugin {
    @EventHandler
    public void onEnable(SubEnableEvent event) {
        // Write enable code here
    }
    @EventHandler
    public void onDisable(SubDisableEvent event) {
        // Write disable code here
    }
}
```
So, what happens here is:<br>
1. You've given SubAPI info about your plugin through `@SubPlugin`<br>
2. You're listening to `SubEnableEvent` and `SubDisableEvent` to enable and disable your plugin respectively.<br>

### Using SubAPI for Hosts
Like the other editions, most of Base-API can be accessed through the method `SubAPI.getInstance()` or through events, however the SubServers part of the API of the code more closely resembles the API for [SubServers.Client](#subserverssync--subserversclient) (being SubData packet based). Info about your plugin if needed can be retrieved through the events.