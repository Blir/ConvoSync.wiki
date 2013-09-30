###The Commands <a name="wiki-user-commands"></a>
<table width="100%">
<tr>
    <th width="25%">Command</td>
    <th width="25%">Permission</td>
    <th>Description</td>
</tr>
<tr>
    <td>/convosync setip &lt;ip&gt;</td>
    <td>convosync.convosync</td>
    <td>Sets the IP or hostname of the ConvoSync server for the ConvoSync plugin to connect to.</td>
</tr>
<tr>
    <td>/convosync setport &lt;port&gt;</td>
    <td>convosync.convosync</td>
    <td>Sets the port of the ConvoSync server for the ConvoSync plugin to connect to.</td>
</tr>
<tr>
    <td>/convosync setmaxplayers &lt;max player number&gt;</td>
    <td>convosync.convosync</td>
    <td>Sets the maximum player count at which this Minecraft server sync's chat. Users which connect to the server after the maximum player count has been reached will not be publicly transmitted across the server or client; private messages and server commands will still work.</td>
</tr>
<tr>
    <td>/convosync reconnect</td>
    <td>convosync.convosync</td>
    <td>Disconnects (if connected) from the ConvoSync server then connects again.</td>
</tr>
<tr>
    <td>/convosync disconnect</td>
    <td>convosync.convosync</td>
    <td>Disconnects from the ConvoSync server.</td>
</tr>
<tr>
    <td>/convosync status</td>
    <td>convosync.convosync</td>
    <td>Displays the connection status of ConvoSync.</td>
</tr>
<tr>
    <td>/convosync users</td>
    <td>convosync.convosync</td>
    <td>Displays current players connected via the ConvoSync server and the respective server name.</td>
</tr>
<tr>
    <td>/csay &lt;message&gt;</td>
    <td>convosync.csay</td>
    <td>Similar to /say, but cross-server.</td>
</tr>
<tr>
    <td>/ctell &lt;recipient&gt; &lt;message&gt;</td>
    <td>convosync.ctell</td>
    <td>Just like /tell, but cross-server.</td>
</tr>
<tr>
    <td>/ctellr</td>
    <td>convosync.ctell</td>
    <td>Reply to the last private message you received with "ctell".</td>
</tr>
<tr>
    <td>/ccmd &lt;target server&gt; &lt;command&gt; [args]</td>
    <td>convosync.ccmd</td>
    <td>Similar to regular commands, but cross-server. If the target server name has spaces, include quotes around the name.</td>
</tr>
<tr>
    <td>/togglecs</td>
    <td>convosync.togglecs</td>
    <td>Toggles cross-server chat for whoever executes it. This does not affect cross-server commands and private messages.</td>
</tr>
<tr>
    <td>/csregister</td>
    <td>convosync.csregister</td>
    <td>Registers the current user to use the ConvoSync client and generates a temporary password.</td>
</tr>
</table>

### Notes

* You cannot change the password via command. It must be set in the config.yml file, meaning you must restart the server to change the password.
* On cross-server commands: Be aware when enabling this feature that the plugin has to assume that senders of cross-server commands are OP, meaning a player with the permission to use this command on another server can execute any command on your server.
* The permissions for /togglecs and /csregister default to true.

<table width="100%"><tr><td>Previous: [[Running the ConvoSync Client]], Next: [[ConvoSync Server Commands]]</td></tr></table>