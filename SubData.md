SubData, in a similar fashion to the [Plugin Messaging Channel (PMC)](https://www.spigotmc.org/wiki/bukkit-bungee-plugin-messaging-channel/), allows for the various components in your SubServers network to communicate with each other. However, unlike the PMC, it doesn't rely on a player's connection to send and receive data. This ultimately makes it a better choice to use if you need to send data which is unrelated to players.

## SubData Direct
This is the current edition of SubData. SubServers.Bungee opens a TCP port (default 4391) for other programs to communicate to each other with via JSON Packets. The packets look like this but they're minified:
```
{
  "f": "/127.0.0.1:54366",
  "h": "ExamplePacket",
  "v": "2.11.0a",
  "c": {
    "data": "This is a test packet"
  }
}
```
`f` &mdash; Packet Forward Address (Server-side only, Optional): Connected address to forward packet to.<br>
`h` &mdash; Packet Handle: Used on the receiving end to determine what code to run.<br>
`v` &mdash; Packet Version: Used to determine if the incoming packet is compatible with the receiving code.<br>
`c` &mdash; Packet Contents (Optional): This is the data that will be passed to the receiving code.<br>

Of course, SubAPI handles this all for you, but if you are looking to create a custom application this information may be useful to you. The SubAPI way to create a packet is to create a new class and implement `PacketIn` and/or `PacketOut` and register it via `SubData.registerPacket()`.

### Encryption
SubData supports AES 128, 192, and 256 bit password-based encryption if you need to turn up the security. It does this by encrypting the previously mentioned JSON packets with AES and converting the output to Base64 for compatibility reasons. Here is an example of what this type of encryption can do for you: (256 bit AES)<br>
`{"v":"2.11.0a","h":"SubDownloadLang"}`<br>
This simple language file request now becomes:<br>
`IKT1NyjogzyN4NipY2S5QPBHs1yHisCTtSeYsKlRGua//JaBuL6JGDQX+YlllY6TgO8FuwplFVwr/L821rdNLhAHNO7F2plutLZ7/+L+sXYNQjEd+fvPHio=`<br>

For some installs, java has disabled 192 and/or 256 bit encryption. You can download a fix for this [here](http://www.oracle.com/technetwork/java/javase/downloads/jce8-download-2133166.html). For more information, [click here](https://crypto.stackexchange.com/questions/20524/why-there-are-limitations-on-using-encryption-with-keys-beyond-certain-length).

To enable/disable encryption, go to your SubData settings and use one of the following values for `Encryption`: `None`, `AES-128` (`AES` for short), `AES-192`, or `AES-256`.

## SubData WebDirect
This edition of SubData uses the same JSON protocols as SubData Direct, however the connection is handled by  WebSockets instead of raw TCP connections. This effectively makes SubData compatible with things like web browsers. This edition is not included in SubServers and is [available for download here](https://github.com/ME1312/SubServers-2/tree/master/Artifacts).