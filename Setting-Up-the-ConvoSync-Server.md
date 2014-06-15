This section should be completed first. It is recommended to start the server using a shell or batch script. The following is a sample command to start the ConvoSync server:

```shell
java -jar "ConvoSyncBundle.jar" Port:25000 Name:Blir PluginPassword:asdf SuperPassword:epicpotato server
```

where

* **Port** is the port which the ConvoSync server listens on.
* **Name** is an optional title of the ConvoSync server which will appear in chat if the server sends a message. If the parameter is omitted, the default server name “ConvoSyncServer” will be used instead.
* **PluginPassword** is the password required in the ConvoSync plugin configuration files to connect to the ConvoSync server.
* **SuperPassword** is the password the Super User uses to log in to the ConvoSync client.

Required parameters will be prompted for if not specified on the command line, otherwise, the server should start quietly without further input.

After the ConvoSync server has been run a first time, it can be optionally configured more by editing the “config.properties” file found in the same directory as the server jar. The following is a sample server properties configuration:

```shell
use-prefixes=true
chat-color=3
port: 25000
plugin-password: asdf
super-password: epicpotato
```

where

* **use-prefixes** is an option which, if true, the name of the originating Minecraft server will be displayed before a line of chat originating from that Minecraft server. This affects neither private messages nor those using the ConvoSync client.
* **chat-color** is an option which determines the color in chat that the server name prefixes and ConvoSync client users' names are. For color codes, reference http://www.minecraftwiki.net/wiki/Formatting_codes.
* **port** is the port which the ConvoSync server listens on.
* **plugin-password** is the password the ConvoSync server requires for the ConvoSync plugin to connect.
* **super-password** is the password is the password the Super User uses to log in to the ConvoSync client.
<table width="100%"><tr><td>Previous: [[Quick Start Guide]], Next: [[Setting Up the ConvoSync Plugin]]</td></tr></table>