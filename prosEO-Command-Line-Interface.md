Basic functionality of the CLI
When connecting to the CLI, the user is shown a welcome page:
```
                            /-------\ /-------\
                            |       | |       |
                            |   /---/ |  /-\  |
                            |   \---\ |  | |  |   prosEO - The Processing System for Earth Observation Data
/----\ /----\ /----\ /----\ |       | |  | |  |
|    | |    | |    | | ---+ |   /---/ |  | |  |   Command Line Interface  (v0.5.1)
| {} | |  /-/ | {} | \    \ |   \---\ |  \-/  |
|    | |  |   |    | +--- | |       | |       |   :: Spring Boot ::       (v2.1.6.RELEASE)
|  /-/ \--/   \----/ \----/ \-------/ \-------/
|  |
\--/
 
(Type "help" for help.)
 
prosEO (no mission)>
```
In the example above, the version of the command line interface is an older version than the current one.

By typing **help**, the user is able to access the help pages with basic information around the use of the CLI. All the commands are following:


## General guidelines
In this section, the present guide is including information on the general principles to use the CLI. Concrete examples may follow both for this section but also each command/sub-command wherever possible.

## Command: exit
This command is used in order to exit the CLI. Whether the user is logged in or not, the CLI will be exited if the command is used. 

### help page extract
The help page of the command, retrieved from the CLI, is hereunder:
```
prosEO (NM4T)> exit -h
Terminate the Command Line Interface
Options:
    -h, --help        Show help information for the current command/subcommand level (top level commands, when called from the shell command line)
Positional parameters:
    -- none --
Subcommands:
    -- none --
```

### Example use cases
An example of the use in MS Windows 10's Command Prompt is shown below:
```
prosEO (no mission)> exit
 
C:\...>
```