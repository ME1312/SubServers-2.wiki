SubAPI is the way to access the server manager through custom plugins. This page goes over how get started using it.

> **Topics on This Page:**<br>
> [SubServers.Bungee](https://github.com/ME1312/SubServers-2/wiki/SubAPI#SubServersBungee)<br>
> [SubServers.Host](https://github.com/ME1312/SubServers-2/wiki/SubAPI#SubServersSync)<br>
> [SubServers.Sync](https://github.com/ME1312/SubServers-2/wiki/SubAPI#subserverssync--subserversclient)<br>
> [SubServers.Client](https://github.com/ME1312/SubServers-2/wiki/SubAPI#subserverssync--subserversclient)<br>

### SubAPI via Maven
You may want to use Maven to handle the SubAPI dependency for you. If so, here's the code you need to make it happen.
```xml
<repositories>
    <repository>
        <id>ME1312.net</id>
        <url>https://dev.ME1312.net/maven</url>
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
`version` can be replaced with the [build version](https://dev.me1312.net/jenkins/job/SubServers%20Platform/) of your choice.
<br>
[![](https://img.shields.io/badge/dynamic/xml.svg?label=latest%20build&url=https%3A%2F%2Fdev.me1312.net%2Fmaven%2Fnet%2FME1312%2FSubServers%2FSubServers.Bungee%2Fmaven-metadata.xml&query=%2F%2Fversioning%2Frelease&colorB=blue)](https://dev.me1312.net/jenkins/job/SubServers%20Platform/)<br>

### Using SubAPI as a Soft Dependancy
A "Soft Dependancy" is where your plugin will use SubServers, but it is not required for your plugin to function properly.

First, Make a method to see if SubServers v2.11.2a+ is available using reflection:
```java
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
[https://dev.me1312.net/jenkins/job/SubServers Platform/javadoc/SubServers.Bungee/](https://dev.me1312.net/jenkins/job/SubServers%20Platform/javadoc/SubServers.Bungee/)

### Using SubAPI for Bungee
Most of SubAPI can be accessed using this simple method `SubAPI.getInstance()`, however there's a bit more to it than just that. SubServers.Bungee works by extending BungeeCord classes to add more functionality, and overriding the methods to serve the extended classes. Knowing this, you can use it to your advantage.

__SubAPI Status Listener:__<br>
If you need to listen to the status of SubAPI, you can do so like this:
```java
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
```java
Server server = (serverinfo instanceof Server)?(Server)serverinfo:null;
// This will get you the SubServers wrapped version of a server if that server has been registered within SubServers

SubServer subserver = (serverinfo instanceof SubServer)?(SubServer)serverinfo:null;
// This will get you the server as a SubServer if it was registered as a SubServer in the first place
```

## SubServers.Sync & SubServers.Client
This will show how to use SubAPI for SubServers.Sync and SubServers.Client since they are extremely similar in that regard. For more detailed information visit the page for your platform:<br>
[https://dev.me1312.net/jenkins/job/SubServers Platform/javadoc/SubServers.Sync/](https://dev.me1312.net/jenkins/job/SubServers%20Platform/javadoc/SubServers.Sync/)<br>
[https://dev.me1312.net/jenkins/job/SubServers Platform/javadoc/SubServers.Client.Bukkit/](https://dev.me1312.net/jenkins/job/SubServers%20Platform/javadoc/SubServers.Client.Bukkit/)<br>
[https://dev.me1312.net/jenkins/job/SubServers Platform/javadoc/SubServers.Client.Sponge/](https://dev.me1312.net/jenkins/job/SubServers%20Platform/javadoc/SubServers.Client.Sponge/)

### Using SubAPI for SubServers.Sync/SubServers.Client
Like SubServers.Bungee, SubAPI methods can be accessed using the method `SubAPI.getInstance()`, however here most of the API is SubData packet based. This means you will have to create your own packets, or use the ones provided to you in the `Network.Packet` package. For more info on SubData [click here](https://github.com/ME1312/SubServers-2/wiki/SubData), to see what the JSON responses are for packets, [click here](https://github.com/ME1312/SubServers-2/tree/master/SubServers.Bungee/src/net/ME1312/SubServers/Bungee/Network/Packet).

## SubServers.Host
This will show how to use SubAPI for SubServers.Host. For more detailed information visit this page:<br>
[https://dev.me1312.net/jenkins/job/SubServers Platform/javadoc/SubServers.Host/](https://dev.me1312.net/jenkins/job/SubServers%20Platform/javadoc/SubServers.Host/)

### GalaxiAPI
[GalaxiEngine](https://github.com/ME1312/GalaxiEngine) is the backend that drives SubServers.Host as a standalone application. It provides most of the basic API methods you've come to expect, for example:
* A Plugin Manager
* An Event API
* Configuration APIs
* A Task Scheduler API

So, you're going to have to import GalaxiAPI to have SubServers.Host load your plugins. [Maven details](https://github.com/ME1312/GalaxiEngine/wiki/Usage#galaxi-via-maven)

### Creating your plugin
Plugin structure is pretty simple, all you need is a main class annotated with `@Plugin`:
```java
import net.ME1312.Galaxi.Event.GalaxiStartEvent;
import net.ME1312.Galaxi.Event.GalaxiStopEvent;
import net.ME1312.Galaxi.Plugin.Plugin;
import net.ME1312.Galaxi.Library.Event.Subscribe;

@Plugin(name = "ExamplePlugin", version = "1.0.0a", authors = "ME1312")
public class ExamplePlugin {
    
    @Subscribe
    public void onEnable(GalaxiStartEvent event) {
        // Write enable code here
    }
    
    @Subscribe
    public void onDisable(GalaxiStopEvent event) {
        // Write disable code here
    }
}
```
So, what happens here is:<br>
1. You've given GalaxiEngine info about your plugin through `@Plugin`<br>
2. You're listening to `GalaxiStartEvent` and `GalaxiStopEvent` to enable and disable your plugin respectively.<br>

### Using SubAPI for Hosts
Most of SubAPI of the code more closely resembles the API for [SubServers.Client](#subserverssync--subserversclient) (being SubData packet based). To access GalaxiAPI, call to `Galaxi.getInstance()`.