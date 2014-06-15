# Start the ConvoSync Server
1. Open up the command prompt or terminal and navigate to the same directory as ConvoSyncBundle.jar
2. Enter the following and press enter

    ```
java -jar "ConvoSyncBundle.jar" Port:25000 PluginPassword:asdf SuperPassword:epicpotato server
    ```

3. (Optional) Op yourself by typing `/users op <name>`

If you still have trouble, check out this section: [Setting Up the ConvoSync Server](https://github.com/Blir/ConvoSync/wiki/Setting-Up-the-ConvoSync-Server)

# Install the ConvoSync Plugin
1. Place ConvoSyncBundle.jar in your plugins folder and restart the Minecraft server
2. Stop the Minecraft server
3. Edit plugins/ConvoSync/config.yml as follows
    * Change the IP from `X` to `127.0.0.1`
    * Change the password from `X` to `asdf`
    * Save the file and start up the Minecraft server again
Repeat steps 1-3 for each server you wish to connect together

If you still have trouble, check out this section: [Setting Up the ConvoSync Plugin](https://github.com/Blir/ConvoSync/wiki/Setting-Up-the-ConvoSync-Plugin)

# Try Out the ConvoSync Client
1. Log into the Minecraft server through your normal Minecraft client
2. Make sure you are opped and or have the correct permission nodes and type `/csregister` to get a temporary password
3. Try double-clicking ConvoSyncBundle.jar
4. For the `IP & Port`, enter `127.0.0.1:25000`
5. For `MC User Name`, enter the Minecraft user you typed `csregister` with
6. For `CS Password`, enter the temporary password you were given in game
7. Make sure you are logged out of Minecraft and press `Login`

If you still have trouble, check out these sections:
* [Running the ConvoSync Client](https://github.com/Blir/ConvoSync/wiki/Running-the-ConvoSync-Client)
* [Appendix II - Opening the Client without Scripts](https://github.com/Blir/ConvoSync/wiki/Appendix-II---Opening-the-Client-without-Scripts)

<table width="100%"><tr><td>Previous: [[Overview of ConvoSync]], Next: [[Setting Up the ConvoSync Server]]</td></tr></table>