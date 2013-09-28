### The Commands

```shell
/exit [force]
```

> Closes the server socket and exits the program. If you include the force argument, it will force the server to close. Use this if the server has trouble closing on its own.

```shell
/stop [force]
```

> Same as /exit.

```shell
/reconnect
```

> Closes the server socket and then reopens it.

```shell
/restart
```

> Completely restarts the ConvoSync server.

```shell
/setcolor [color]
```

> Sets the chat color used for the server name and GUI client name prefixes (details below).

```shell
/setuseprefix [true|false]
```

> Configures whether the server name is used as a prefix in chat.

```shell
/kick <port>
```

> Closes the connection on the specified port (details below).

```shell
/list
```

> Lists all connected clients.

```shell
/users <list>
```

> Lists all known online Minecraft users and all registered ConvoSync client users.

```shell
/users <op> <name>
```

> OPs the specified ConvoSync client user. This allows them to send cross-server commands from the ConvoSync client.

```shell
/users <unregister> <name>
```

> Unregisters the specified ConvoSync client user. They will have to re-register to use the ConvoSync client.

```shell
/name [name]
```

> Sets your name to the given name.

```shell
/help
```

> Prints all commands.

```shell
/debug
```

> Toggles debug mode.

```shell
/version
```

> Prints the current version.

### Note
* The /setcolor command accepts a single character, so do not include the section (§) symbol. Just include the part that comes afterward. Use this page for reference on what character you need to send: http://www.minecraftwiki.net/wiki/Formatting_codes
* To use the /kick command, first use /list to identify the appropriate port, then kick that port with /kick.

<table width="100%"><tr><td>Previous: [[ConvoSync Plugin Commands]], Next: [[Appendix I – Batch and Shell Scripts]]</td></tr></table>