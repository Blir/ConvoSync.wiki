### The Commands

```shell
/convosync setip <ip>
```

> Sets the IP or hostname of the ConvoSync server for the ConvoSync plugin to connect to.


```shell
/convosync setport <port>
```

> Sets the port of the ConvoSync server for the ConvoSync plugin to connect to.

```shell
/convosync setmaxplayers <max player number>
```

> Sets the maximum player count at which this Minecraft server sync's chat. Users which connect to the server after the maximum player count has been reached will not be publicly transmitted across the server or client; private messages and server commands will still work.

```shell
/convosync reconnect
```

> Disconnects (if connected) from the ConvoSync server then connects again.

```shell
/convosync disconnect
```

> Disconnects from the ConvoSync server.

```shell
/convosync status
```

> Displays the connection status of ConvoSync.

```shell
/csay <message>
```

> Similar to /say, but cross-server.

```shell
/ctell <recipient> <message>
```

> Like /tell, but cross-server.

```shell
/ccmd <target server> <command> [args]
```

> Similar to regular commands, but cross-server. If the target server name has spaces, include quotes around the name.

```shell
/togglecs
```

> Toggles cross-server chat for whoever executes it. This does not affect cross-server commands and private messages.

```shell
/csregister
```

> Registers the current user to use the ConvoSync client and generates a temporary password.

```shell
/convosync users
```

> Displays current players connected via the ConvoSync server and the respective server name.

### Permissions

```shell
convosync.*
```

> Gives access to all of the following commands

```shell
convosync.csay
```

> Gives access to /csay. Must also have permission to use /say.

```shell
convosync.ctell
```

> Gives access to /ctell

```shell
convosync.ccmd
```

> Gives access to /ccmd

```shell
convosync.togglecs
```

> Gives access to /togglecs

```shell
convosync.csregister
```

> Gives access to /csregister

```shell
convosync.convosync
```

> Gives access to /convosync

### Notes

* You cannot change the password via command. It must be set in the config.yml file, meaning you must restart the server to change the password.
* On cross-server commands: Be aware when enabling this feature that the plugin has to assume that senders of cross-server commands are OP, meaning a player with the permission to use this command on another server can execute any command on your server.
* The permissions for /togglecs and /csregister default to true.