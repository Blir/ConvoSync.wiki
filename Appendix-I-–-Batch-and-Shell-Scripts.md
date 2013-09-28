## Batch Scripts (for Windows)
#### Start ConvoSync Server: (name it “start_server.bat”)

```batch
@echo off
java -jar "ConvoSyncBundle.jar" Port:25000 Name:Blir PluginPassword:asdf server
pause
```

#### Start ConvoSync Client: (name it “start_client.bat”)

```batch
@echo off
start javaw -jar "ConvoSyncBundle.jar" IP:127.0.0.1 Port:25000 Name:MyMCUsername Password:asdf
```

## Shell Scripts (for Linux and Mac OS X)
#### Start ConvoSync Server: (name it “start_server.sh”)

```shell
#!/bin/bash
java -jar "ConvoSyncBundle.jar" Port:25000 Name:Blir PluginPassword:asdf server
```

#### Start ConvoSync Client: (name it “start_client.sh”)

```shell
#!/bin/bash
java -jar "ConvoSyncBundle.jar" IP:127.0.0.1 Port:25000 Name:MyMCUsername Password:asdf
```

### Note
* The ConvoSync server cannot be run with a graphical interface at this time.

<table width="100%"><tr><td>Previous: [[ConvoSync Server Commands]], Next: [[Appendix II - Opening the Client without Scripts]]</td></tr></table>