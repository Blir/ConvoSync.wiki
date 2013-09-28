###The Commands <a name="wiki-user-commands"></a>
<table width="100%">
<tr>
    <th width="35%">Command</td>
    <th width="25%">Permission</td>
    <th>Description</td>
</tr>
<tr>
    <td>/exit [force]</td>
    <td></td>
    <td>Closes the server socket and exits the program. If you include the force argument, it will force the server to close. Use this if the server has trouble closing on its own.</td>
</tr>
<tr>
    <td>/stop [force]</td>
    <td></td>
    <td>Same as /exit.</td>
</tr>
<tr>
    <td>/reconnect</td>
    <td></td>
    <td>Closes the server socket and then reopens it.</td>
</tr>
<tr>
    <td>/restart</td>
    <td></td>
    <td>Completely restarts the ConvoSync server.</td>
</tr>
<tr>
    <td>/setcolor [color]</td>
    <td></td>
    <td>Sets the chat color used for the server name and GUI client name prefixes (details below).</td>
</tr>
<tr>
    <td>/setuseprefix [true|false]</td>
    <td></td>
    <td>Configures whether the server name is used as a prefix in chat.</td>
</tr>
<tr>
    <td>/kick <port></td>
    <td></td>
    <td>Closes the connection on the specified port (details below).</td>
</tr>
<tr>
    <td>/list</td>
    <td></td>
    <td>Lists all connected clients.</td>
</tr>
<tr>
    <td>/users <list></td>
    <td></td>
    <td>Lists all known online Minecraft users and all registered ConvoSync client users.</td>
</tr>
<tr>
    <td>/users <op> <name></td>
    <td></td>
    <td>OPs the specified ConvoSync client user. This allows them to send cross-server commands from the ConvoSync client.</td>
</tr>
<tr>
    <td>/users <unregister> <name></td>
    <td></td>
    <td>Unregisters the specified ConvoSync client user. They will have to re-register to use the ConvoSync client.</td>
</tr>
<tr>
    <td>/name [name]</td>
    <td></td>
    <td>Sets your name to the given name.</td>
</tr>
<tr>
    <td>/help</td>
    <td></td>
    <td>Prints help text for all commands.</td>
</tr>
<tr>
    <td>/debug</td>
    <td></td>
    <td>Toggles debug mode.</td>
</tr>
<tr>
    <td>/version</td>
    <td></td>
    <td>Prints the current version.</td>
</tr>
</table>

### Note
* The /setcolor command accepts a single character, so do not include the section (§) symbol. Just include the part that comes afterward. Use this page for reference on what character you need to send: http://www.minecraftwiki.net/wiki/Formatting_codes
* To use the /kick command, first use /list to identify the appropriate port, then kick that port with /kick.

<table width="100%"><tr><td>Previous: [[ConvoSync Plugin Commands]], Next: [[Appendix I – Batch and Shell Scripts]]</td></tr></table>