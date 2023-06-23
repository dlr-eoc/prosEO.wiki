# Command Line Interface (CLI) Guide - Introduction

Two prosEO user interfaces are provided for managing and monitoring prosEO: The browser-based prosEO Graphical User Interface (GUI) and the command-line-based prosEO Command Line Interface (CLI).

A CLI syntax overview is available [here](https://dlr-eoc.github.io/prosEO/proseo-ui/proseo-ui-cli/syntax.html#top).

## Welcome Page

When connecting to the CLI, the user is shown a welcome page (versions might differ):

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

## (Global) Options

- Information on commands and sub-commands can be accessed with the options `-h` or `--help`, see above.
- Starting prosEO with the option `version` shows the CLI version and exits the CLI.
- Starting prosEO with the option `identFile` and a path to a file containing user name (without mission prefix) and password (in two separate lines) completes the login. The file will only be read, if it is only readable by the current system user (as far as warranted by the operating system).


## General Commands

- The `exit` command terminates the CLI. [More details.](prosEO-CLI-5_Clear-And-Exit)
- The `help` command can be used to retrieve general information and displays the CLI syntax. [More details.](prosEO-CLI-4_Help)
- The `clear` command clears the terminal screen, but not the scrollback buffer. [More details.](prosEO-CLI-5_Clear-And-Exit)
- The command `login` is used in order to login as a specific user to a specific mission. The user is prompted to enter a username and password. The command is granting the users access to a series of commands that are not available when logged out. The commands that can be used without login are: exit, help, clear, login, mission show. All the other commands require login. The system is not allowing the user to notice that the password is being typed/entered. [More details.](prosEO-CLI-2_Login)
- The `logout` command is  needed to log out. No commands except exit, help, clear, login, and mission show will be accepted after logout. [More details.](prosEO-CLI-3_Logout)

## Specific Commands

#### Managing prosEO missions, spacecrafts and orbits

A [tutorial on creating and configuring missions](Creating-and-Configuring-a-Missions) is provided.

- The [mission sub-commands](https://dlr-eoc.github.io/prosEO/proseo-ui/proseo-ui-cli/syntax.html#mission) are used to create and/or configure an earth observation mission. As stated above, the only sub-command that works without login is the sub-command show.
- The [orbit sub-commands](https://dlr-eoc.github.io/prosEO/proseo-ui/proseo-ui-cli/syntax.html#orbit) are used to manage orbits for a given spacecraft.

#### Managing prosEO orders and jobs

A [tutorial on defining and running processing orders](Defining-and-Running-Processing-Orders) is provided.

- The [order sub-commands](https://dlr-eoc.github.io/prosEO/proseo-ui/proseo-ui-cli/syntax.html#order) are used to manage processing orders.
- The [job sub-commands](https://dlr-eoc.github.io/prosEO/proseo-ui/proseo-ui-cli/syntax.html#job) are used to manage jobs, i.e. collections of job steps required to fulfill a processing order.

#### Managing prosEO processor classes, versions and configurations

A [tutorial on configuring processor classes, versions and configurations](Creating-and-Configuring-a-Mission#configure-processor-classes,-versions-and-configurations) is provided.

- The [processor sub-commands](https://dlr-eoc.github.io/prosEO/proseo-ui/proseo-ui-cli/syntax.html#processor) are used to manage processor classes, processors, configurations and configured processors.
- The [configuration sub-commands](https://dlr-eoc.github.io/prosEO/proseo-ui/proseo-ui-cli/syntax.html#configuration) are used to manage processor configurations, consisting of configuration files and template information for creating job orders files for the associated processor.

#### Managing prosEO product classes and selection rules

- The [product class sub-commands](https://dlr-eoc.github.io/prosEO/proseo-ui/proseo-ui-cli/syntax.html#productclass) are used to manage product classes.
- The [product sub-commands](https://dlr-eoc.github.io/prosEO/proseo-ui/proseo-ui-cli/syntax.html#product) are used to manage products.

#### Ingesting and managing prosEO products

- The [ingest sub-commands](https://dlr-eoc.github.io/prosEO/proseo-ui/proseo-ui-cli/syntax.html#ingest) are used to ingest all products into the storage manager of the given processing facility.
- Selection rules define the input/source product classes and the respective retrieval policies necessary to produce a given output/target product class. They are managed by the ingest sub-command [rule](https://dlr-eoc.github.io/prosEO/proseo-ui/proseo-ui-cli/syntax.html#rule).

#### Managing prosEO user accounts and user groups

A [tutorial on using the role-based access model](Using-the-Role-based-Access-Model) is provided.

- The [user sub-commands](https://dlr-eoc.github.io/prosEO/proseo-ui/proseo-ui-cli/syntax.html#user) are used to manage users (note that user names are stored with a mission prefix in the user database, but the mission prefix is not used in the command-line interface).
- The [password command](https://dlr-eoc.github.io/prosEO/proseo-ui/proseo-ui-cli/syntax.html#password) is used to interactively change the password of the logged in user, or of the named user, if executed by a user with user manager permissions.
- The [group sub-commands](https://dlr-eoc.github.io/prosEO/proseo-ui/proseo-ui-cli/syntax.html#group) are used to manage user groups.

#### Managing prosEO processing facilities

- A processing facility is the runtime environment for the data and quality control CFIs and for the prosEO Storage Manager. The [facility sub-commands](https://dlr-eoc.github.io/prosEO/proseo-ui/proseo-ui-cli/syntax.html#facility) are used to manage processing facilities.
