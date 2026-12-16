# Configuration
## Tray
The _Tray_ application loads a configuration file with a fixed name of `config-tray.json` from the current working directory.  This file is optional and if it does not exist, a default one will be created automatically.  The path to the configuration file can also be specified in a system environment variable called `CTRAY_CONFIG`.  The specification for this configuration file is:

[JSON schema file](https://github.com/c-toolbox/C-Troll/blob/master/resources/schema/application/tray.schema.json)

`port` \[ 0 < number < 65535 \]
 > This specifies the port at which network connections are received.  On some operating systems, choosing a port < 1024 will require the application to run with elevated privileges.

`secret` *optional* \[ string \]
 >  This value is a secret string that has to be sent by the `C-Troll` application in order to authenticate itself.  If the wrong string is send, any command is ignored.  The default value for this is the empty string, which disables authentication.

`showWindow` *optional* \[ boolean \]
 > If this value is set to `true`, the window of the Tray will be shown.  Otherwise, the default, the application will automatically be minimized to a tray application

`logFile` *optional* \[ boolean \]
 > Determines whether the Tray application should write the log messages to a file at all or not

`logRotation` \[ object \]
 > If this value is present, a regular log rotation is performed in which the created log file is purged and optionally backed up before.  This object has two optional keys `frequency` \[ integer \] which specifies the frequency of log rotations in hours and `keepPrevious` \[ boolean \] that determines whether the previous logs should be backed up or not. The log backups follow the naming scheme `log_tray_{date}-{index}.txt` where the `date` is the date at which the log rotation was performed and an optional `index` for the case when there are more than one log rotations per day.

## C-Troll
[JSON schema file](https://github.com/c-toolbox/C-Troll/blob/master/resources/schema/application/ctroll.schema.json)

### `config.json`
The _C-Troll_ application loads a configuration with a fixed name of `config.json` from the current working directory.  The path to the configuration file can also be specified in a system environment variable called `CTROLL_CONFIG`.

`applicationPath` \[ string \]
 > Specifies the location relative to the configuration file from which application configurations are loaded.  Every file with the `.json` extension will be automatically added, even if they are in subdirectories.

`clusterPath` \[ string \]
 > Specifies the location relative to the configuration file from which the cluster information are loaded.  Every file with the `.json` extension will be automatically added, even if they are in subdirectories.

`nodePath` \[ string \]
 > Specifies the location relative to the configuration file from which the information about nodes are loaded.  Every file with the `.json` extension will be automatically added, even if they are in subdirectories.

`removalTimeout` \[ integer \]
 > Specifies the timeout (in milliseconds) after which a successfully finished process is removed from the process list.  The default value for this is 15000 ms or 15 seconds

`logRotation` \[ object \]
 > If this value is present, a regular log rotation is performed in which the created log file is purged and optionally backed up before.  This object has two optional keys `frequency` \[ integer \] which specifies the frequency of log rotations in hours and `keepPrevious` \[ boolean \] that determines whether the previous logs should be backed up or not. The log backups follow the naming scheme `log_ctroll_{date}-{index}.txt` where the `date` is the date at which the log rotation was performed and an optional `index` for the case when there are more than one log rotations per day.  The log files are stored in the same directory where the configuration files are located.

`showShutdownButton` *optional* \[ boolean \]
 > If this is set to true, the cluster widgets will show the option to completely shut down the nodes in addition to restarting them.

`tagColors` \[ array \]
 > This array specifies the colors used for tags in _C-Troll_.  Each object must have a `r`, `g`, and `b` key that specifies the colors in RGB space, where each value must be between 0 and 255.  Each object can also have an optional `tag` entry that is a string which specifies if this color applies to a specific tag used in an application.  The order of colors that are used for all tags that are not specified is undefined but will remain the same as long as no tags are added.  The default colors are a subset of the colors from [here](https://en.wikipedia.org/wiki/Help:Distinguishable_colors).

`restGeneral` \[ object \]
 > If this object is specified, _C-Troll_ will open a port that can be used for REST queries against the application.  Connections from any computer are allowed to connect to this port (see `restLoopback` for an alternative).  See [[Rest]] for more information about the type of commands that can be sent.  The optional `username` and `password` \[ string \] values are used to enforce a "basic HTTP authentication" for all API access functions.  By default both `username` and `password` are empty which means that no authentication is used.  Another optional parameter `port` \[ int \] sets the port at which the REST API is accessible at, which defaults to 7000.  Finally, if the `allowCustomPrograms` parameter is set to `true` (default is `false`), it is possible for the REST API to start arbitrary applications on the nodes.  Only enable this if you are sure about the security of the network and that only trusted computers are able to send REST commands.

`restLoopback` \[ object \]
 > If this object is specified, _C-Troll_ will open a port that can be used for REST queries against the application.  Connections from any computer are allowed to connect to this port (see `restGeneral` for an alternative).  See [[Rest]] for more information about the type of commands that can be sent.  The optional `username` and `password` \[ string \] values are used to enforce a "basic HTTP authentication" for all API access functions.  By default both `username` and `password` are empty which means that no authentication is used.  Another optional parameter `port` \[ int \] sets the port at which the REST API is accessible at, which defaults to 7000.  Finally, if the `allowCustomPrograms` parameter is set to `true` (default is `false`), it is possible for the REST API to start arbitrary applications on the nodes.  Only enable this if you are sure about the security of the network and that only trusted computers are able to send REST commands.

### Nodes
Each node file specifies the information about a single node (i.e., computer) that can be controlled by the _C-Troll_ applications.  The configuration file has the following specifications:

[JSON schema file](https://github.com/c-toolbox/C-Troll/blob/master/resources/schema/config/node.schema.json)

`name` \[ string \]
 > The name of this node.  This name is used both internally as well as human-readable name.  The node names of all nodes that are loaded in _C-Troll_ have to be unique.  If there are two or more nodes that share a common name, the loading of the configuration file will fail.

`ip` \[ string \]
 > The IPv4 or IPv6 address of the node.  

`port` \[ 0 < number < 65535 \]
 > The port at which the node is available.

`secret` *optional* \[ string \]
 > The optional secret string that is used to authenticate communication with the _Tray_ application.  The value specified in here has to be the same as specified in the `config-tray.json` configuration of the node.

`description` *optional* \[ string \]
 > A human-readable description of the Node that is presented to the user as tooltips in the editor and the _C-Troll_ applications

### Clusters
Each cluster specifies a group of nodes that are controlled as a unit.  The _cluster_ is the atomic unit at which commands in _C-Troll_ are operated, so if, for example, a single node needs to be controlled, it has to be managed as a cluster that contains only the one node.

[JSON schema file](https://github.com/c-toolbox/C-Troll/blob/master/resources/schema/config/cluster.schema.json)

`name` \[ string \]
 > The name of the cluster.  The name is used both internally as well as a human-readable name of the cluster.  The names of all clusters that are loaded in _C-Troll_ have to be unique.  If there are two or more clusters that share a common name, the loading of the configuration file will fail.

`enabled` *optional* \[ boolean \}
 > This value specifies whether the cluster that is described in this configuration file is active or not.  If this value is set to `false`, it is the same behavior as if this configuration file doesn't exist in the first place.  The default value for this is `true`.

`description` *optional* \[ string \]
 > A human-readable description of the Cluster that is presented to the user as tooltips in the editor and the _C-Troll_ applications
 
`nodes` \[ list of strings \]
 > This is a list of all of the names of nodes that belong to this cluster.  Each value in this list have to correspond to the `Node::name` also loaded in these configuration files.  If a value specifies a name that does not belong to any node, the loading of the configuration file fails.

### Programs
Each file specifies a single program that can be started on a number of clusters with different configurations.  Clusters and configurations are orthogonal to each other, meaning that it is assumed that every configuration can run on every cluster.  If this is not desired, consider creating two files instead.

[JSON schema file](https://github.com/c-toolbox/C-Troll/blob/master/resources/schema/config/program.schema.json)

`name` \[ string \]
 > The name of the application that will appear both internally as well as a human-readable name.  The name for each application has to be unique among all applications loaded such that no two applications shall have the same name or the loading of the configuration files will fail.

`executable` \[ string \]
 > The path to the executable that will be executed with this application.  This path needs to be the same on all nodes of the cluster for which this application is executed.  Furthermore, it is recommended, but not required, for this path to be an absolute path in the file system.

`commandlineParameters` *optional* \[ string \]
 > These are command-line parameters that are passed to the executable regardless of which configuration is chosen.  The default value for this parameter is the empty string, which will cause no additional command-line parameters to be passed to the executable.

`workingDirectory` *optional* \[ string \]
 > This value specifies the current working directory from which the executable will be executed.  If this value is not set, the location of the executable will be used instead.

`tags` *optional* \[ list of strings \]
 > This lists a number of tags that are associated to this application.  There is no limit on which tags can be used on applications and _C-Troll_ will automatically group applications based on the list of tags that are used among all applications.  The only limitation here is that the empty string is not allowed as a tag.

`clusters` \[ list of objects\]
 > This specifies the list of clusters on which this application can be started.  Each object in this list must contain a `name` attribute that corresponds to a `Cluster::name` also loaded by the configuration files.  If a value in this list does not correspond to the name of a cluster, the loading of the configuration files will fail.  An optional `parameters` string specifies any commandline arguments that are provided if the program is started on this cluster.

`shouldForwardMessages` *optional* \[ boolean \]
 > This value controls whether child processes on the trays should forward their StdOut and StdErr message pipes to the C-Troll application.  Messages are being transmitted whenever they arrive at the Tray, i.e., when the stream is flushed by the child process.

`delay` *optional* \[ number \]
 > This value specifies a delay in milliseconds that the C-Troll application should wait between starting each node in a cluster.  The default value is the same as specifying `0` meaning that no waiting occurs.

`enabled` *optional* \[ boolean \]
 > This signals to C-Troll whether the program configured is currently active or not. It is not possible start a disabled program and they will not show up in the list, behaving the same as if this configuration file does not exist.

`description` *optional* \[ string \]
 > A human-readable description of the Program that is presented to the user as tooltips in the editor and the _C-Troll_ applications

`preStart` *optional* \[ string \]
 > A script that gets executed on the C-Troll computer before this program starts

`configurations` *optional* \[ list of objects \]
 > Configurations are optional ways of starting the application with specific command-line parameters.  Each value of this list has to specify the `name` of the configuration that is used internally as well as for the human-readable string.  All configurations for a specific application have to be unique.  The optional `parameters` are the command-line parameters that are passed to the executable if this configuration is started.  Lastly, the `description` parameter can be used as a human-readable description describing what the configuration can be used for


### Programs from Lua scripts
Programs can also be described by Lua scripts, as well as by JSON files. A script is a file with the `.lua` extension in the program folder (`applicationPath`) or any of its subfolders. Scripts are useful when many programs follow the same pattern. For example, a script can create one program for each installed version of an application, where JSON would need a separate file for every version.

C-Troll runs every script when it starts. A program created by a script behaves exactly like a program from a JSON file. It is checked against the same schema, can be started on the same clusters, and is shown in the same lists.

#### What a script returns
A script has to `return` exactly one table, which is either:

- **a single program**: a table with the same keys as a program JSON file (see [Programs](#programs)), or
- **a list of programs**: a list of such tables. An empty table (`return {}`) is an empty list and creates no programs. A script can return `{}` to add nothing, for example on a computer where the application is not installed.

```lua
-- Creates one program for every installed version of an application
local root = "C:/Programs/Example"

local versions = ctroll.directories(root)
if not versions then
  -- The folder does not exist on this computer, so there is nothing to add
  return {}
end

local programs = {}
for _, version in ipairs(versions) do
  local folder = root .. "/" .. version
  local executable = folder .. "/bin/example.exe"

  if ctroll.exists(executable) then
    table.insert(programs, {
      version = 1,
      name = "Example " .. version,
      executable = executable,
      workingDirectory = folder,
      tags = { "example" },
      delay = 250,
      configurations = {
        { name = "Default" },
        { name = "Windowed", parameters = "--windowed" }
      },
      clusters = {
        { name = "Local" }
      }
    })
  end
end

return programs
```

A shorter example is in [`example/applications/generated.lua`](https://github.com/c-toolbox/C-Troll/blob/master/example/applications/generated.lua).

#### How Lua values are converted
The returned table is converted into the same structure as a JSON file:

| Lua | Becomes |
|---|---|
| Table whose keys are exactly `1, 2, …, n` | List |
| Table whose keys are all strings | Object |
| Empty table `{}` | Empty list |
| String, boolean | String, boolean |
| Integer (`250`) | Integer |
| Number with a fraction (`1.5`, or the result of `/`) | Floating-point number |

These cause an error:
- A table that mixes list entries and named keys
- A list with holes, for example `{ "a", nil, "c" }`
- Any other type of value, such as a function

Integer fields such as `delay` should be written as integers. In Lua, `/` always gives a floating-point number (`1000 / 2` is `500.0`), so use `//` for integer division.

A key that is set to `nil` does not exist, so `description = nil` is the same as leaving `description` out.

#### Available functions
A script can use the full Lua standard library (`string`, `table`, `math`, `os`, `io`, …). For example, it can read environment variables with `os.getenv` or read files with `io.open`.

The Lua standard library cannot list the contents of a folder, so C-Troll adds these functions:

| Function | Returns |
|---|---|
| `ctroll.directories(path)` | A sorted list of the names of all subfolders of `path`, or `nil` and an error message if `path` can't be read |
| `ctroll.files(path)` | A sorted list of the names of all files in `path`, or `nil` and an error message if `path` can't be read |
| `ctroll.exists(path)` | `true` if a file or folder exists at `path`, otherwise `false` |

All paths and names are UTF-8 strings. Relative paths, in these functions and in the standard library, are relative to the **working directory of C-Troll**, not to the script. Absolute paths are the safer choice.

#### Loading and errors
- **One file at a time:** If a script fails to run, or any of its programs is invalid, *none* of that script's programs are loaded. Programs from other files are not affected.
- **Error messages:** Errors are logged with the script's file name and line number, for example `generated.lua:12: …`. If one program in a returned list is invalid, the message names its position (counting from 1) and its name, for example `Program #2 ('Example 1.1'): …`.
- **Unique names:** Program names have to be unique across all JSON files and Lua scripts. This is easy to get wrong when a script creates many programs. If several programs share a name, only the first one is used and an error is logged.
- **Unknown names:** Programs from scripts must refer to existing clusters and nodes, just like JSON files.
- **Script format:** Scripts must be Lua source text; precompiled Lua bytecode is rejected. A UTF-8 byte order mark at the start of the file is allowed.

#### Things to keep in mind
- **Every** `.lua` file in the program folder and its subfolders is run as a program script. Helper code that is shared between scripts must be stored outside the program folder, and loaded from there with `dofile` or `require`.
- C-Troll reloads its configuration when a script changes. It only watches the scripts themselves, not the folders or files that a script reads. If a new version of an application is installed, C-Troll has to be restarted, or the script saved again, before the new program appears.
- Scripts run on the computer that runs C-Troll, not on the nodes. `ctroll.exists` and `ctroll.directories` check that computer's file system. This matters if the nodes do not have the same folder layout.
- The Editor cannot edit Lua scripts. Double-clicking a script in the Editor opens it in the application that is registered for `.lua` files.