The ConvoSync client is designed for users who wish to communicate with the ConvoSync server without loading up Minecraft. It is recommended to start the client using the ConvoSync client launcher and updater available here:

https://github.com/Talkarcabbage/ConvoSync-Launcher/releases

Alternatively, a shell or batch script can be used. The following is a sample command to start the ConvoSync client:

```
java -jar "ConvoSyncBundle.jar" IP:127.0.0.1 Port:25000 Name:MyMCUsername Password:asdf
```

where

* **IP** is the IP which the ConvoSync server is on.
* **Port** is the port which the ConvoSync server listens on.
* **Name** is the Minecraft username the client will be representing.
* **Password** is the password defined by the user when registering using the `csregister` command.

You may also run the ConvoSync client simply by running the jar file with Java. See [Appendix II - Opening the Client without Scripts](https://github.com/Blir/ConvoSync/wiki/Appendix-II---Opening-the-Client-without-Scripts) for more details.

### Logging on as Super User

To log into the ConvoSync client as the Super User, log in to the client with the username `~` and the SuperPassword as defined in config.properties or the server command line parameter.

The Super User has the same privileges as a normal opped user, however the Super User can be convenient to use since it does not require the user to previously register using `csregister`.

<table width="100%"><tr><td>Previous: [[Setting Up the ConvoSync Plugin]], Next: [[ConvoSync Plugin Commands]]</td></tr></table>