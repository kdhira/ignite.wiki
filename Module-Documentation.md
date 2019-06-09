# Modules
- [`arguments`](#arguments)
- [`colors`](#colors)
- [`commands`](#commands)
- [`deployable`](#deployable)
- [`import`](#import)
- [`print`](#print)
- [`provision`](#provision)
- [`puppet_module`](#puppet_module)
- [`reactor`](#reactor)
- [`ssh`](#ssh)
- [`sudo`](#sudo)

<a name="arguments"></a>
# arguments

| Property | Value |
| ---: | :--- |
| Since | [`v0.2.0`](https://github.com/kdhira/ignite/releases/tag/v0.2.0) |
| Dependents | _none_ |
| Dependencies | _none_ |
| Doc Version | [`1.0.0-alpha`](https://github.com/kdhira/ignite/releases/tag/v1.0.0-alpha) |

## Variables
| Variable | Default Value | Description
| ---: | :---: | :--- |
| `arguments_config` | `()` | List of the defined arguments. An argument can be registered by appending the a string in the format `"<switch> <output_var> <consume_count>"` where <ul><li>`<switch>` is the name of the argument to register, eg `outputdir` will do processing on `--outputdir`</li><li>`<output_var>` is the variable to save to</li><li>`<consume_count>` is the number of future arguments to consume, and save to `<output_var>`: <ul><li>`0` for boolean arguments</li><li>`1` for single value arguments</li><li> > `1` for mult-variable argument (saved as a list)</li><li>`-1` to consume the rest of the arguments.</li></ul></li></ul> |
| `_arguments_allow_switchless` | `false` | Enable to save all non-matching arguments to `_arguments_switchless`. If left off, any argument not defined in `arguments_config` will cause an error |

<a name="colors"></a>
# colors

| Property | Value |
| ---: | :--- |
| Since | [`v0.2.0`](https://github.com/kdhira/ignite/releases/tag/v0.2.0) |
| Dependents | [`print`](#print) |
| Dependencies | _none_ |
| Doc Version | [`1.0.0-alpha`](https://github.com/kdhira/ignite/releases/tag/v1.0.0-alpha) |

`colors` simply defines some variables that expresses the different terminal colours.

## Variables
| Variable | Default Value | Description
| ---: | :---: | :--- |
| `CLRT` | `\033[0m` | Clear any text formatting |
| `BOLDT` | `\033[1m` | Bold text |
| `BLACK_FG` | `\033[30m` | Set text color to black |
| `RED_FG` | `\033[31m` | Set text color to red |
| `GREEN_FG` | `\033[32m` | Set text color to green |
| `YELLOW_FG` | `\033[33m` | Set text color to yellow |
| `BLUE_FG` | `\033[34m` | Set text color to blue |
| `MAGENTA_FG` | `\033[35m` | Set text color to magenta |
| `CYAN_FG` | `\033[36m` | Set text color to cyan |
| `WHITE_FG` | `\033[37m` | Set text color to white |
| `BLACK_BG` | `\033[40m` | Set background color to black |
| `RED_BG` | `\033[41m` | Set background color to red |
| `GREEN_BG` | `\033[42m` | Set background color to green |
| `YELLOW_BG` | `\033[43m` | Set background color to yellow |
| `BLUE_BG` | `\033[44m` | Set background color to blue |
| `MAGENTA_BG` | `\033[45m` | Set background color to magenta |
| `CYAN_BG` | `\033[46m` | Set background color to cyan |
| `WHITE_BG` | `\033[47m` | Set background color to white |

Use these as standard bash variables in `echo` calls, or use the [`print`](#print) module for predefined color printing functions.

<a name="commands"></a>
# commands

| Property | Value |
| ---: | :--- |
| Since | [`v0.2.0`](https://github.com/kdhira/ignite/releases/tag/v0.2.0) |
| Dependents | _none_ |
| Dependencies | _none_ |
| Doc Version | [`1.0.0-alpha`](https://github.com/kdhira/ignite/releases/tag/v1.0.0-alpha) |

`commands` provides the utility to lookup the what is executable from a Ignite script (ie the implemented commands).

_Note: This module is imported by default._

## Commands
| Command | Description |
| ---: | :--- |
| `commands` | List the commands that are available to execute |


<a name="deployable"></a>
# deployable

| Property | Value |
| ---: | :--- |
| Since | [`v0.2.0`](https://github.com/kdhira/ignite/releases/tag/v0.2.0) |
| Dependents | _none_ |
| Dependencies | [`reactor`](#reactor) |
| Doc Version | [`1.0.0-alpha`](https://github.com/kdhira/ignite/releases/tag/v1.0.0-alpha) |

`deployable` extends off the [`reactor`](#reactor) module, providing a simple `build->push->deploy` pipeline.

## Variables
| Variable | Value | Description
| ---: | :--- | :--- |
| `_reactor_tasks` | `("clean" "resources" "build" "install" "push" "deploy")` | Tasks defined in this reactor pipeline |
| `_reactor_chain` | `("build resources" "install build" "push install" "deploy push")` | The relationships between tasks, where `"task1 task2"` means `task1` depends on `task2` |

## Functions
| Function | Description |
| ---: | :--- |
| `initialize_deployable` | Initializes the reactor. See `reactor -> initialize_reactor` |


<a name="import"></a>
# import

| Property | Value |
| ---: | :--- |
| Since | [`v0.2.0`](https://github.com/kdhira/ignite/releases/tag/v0.2.0) |
| Dependents | _none_ |
| Dependencies | _none_ |
| Doc Version | [`1.0.0-alpha`](https://github.com/kdhira/ignite/releases/tag/v1.0.0-alpha) |

`import` is an internally used module that handles module resolution and importing, as well as script resolution.

## Functions
| Function | Description |
| ---: | :--- |
| `import_module <module>` | Import a module. The search precedence of a module is as follows:<ol><li>in the `modules/` sub-directory to the current working directory</li><li>in a `modules/` sub-directory to a directory seen by `$IGNITE_PATH`</li><li>in the `modules/` sub-directory of the Ignite Installation</li></ol> |



<a name="print"></a>
# print

| Property | Value |
| ---: | :--- |
| Since | [`v0.2.0`](https://github.com/kdhira/ignite/releases/tag/v0.2.0) |
| Dependents | [`puppet_module`](#puppet_module), [`ssh`](#ssh) |
| Dependencies | [`color`](#color) |
| Doc Version | [`1.0.0-alpha`](https://github.com/kdhira/ignite/releases/tag/v1.0.0-alpha) |

`print` is essentially a wrapper around `echo` which colorizing terminal output.

## Functions
| Function | Description |
| ---: | :--- |
| `print_info <message>` | Print `<message>` coloured cyan (`colors -> $CYAN_FG`) |
| `print_success <message>` | Print `<message>` coloured green (`colors -> $GREEN_FG`) |
| `print_warning <message>` | Print `<message>` coloured yellow (`colors -> $YELLOW_FG`) |
| `print_error <message>` | Print `<message>` coloured red (`colors -> $RED_FG`) |
| `print_custom <args>` | Print with `<args>` |


<a name="provision"></a>
# provision

| Property | Value |
| ---: | :--- |
| Since | _?_ |
| Dependents | _none_ |
| Dependencies | _none_ |
| Doc Version | [`1.0.0-alpha`](https://github.com/kdhira/ignite/releases/tag/v1.0.0-alpha) |

Subject to deletion or refactoring...

<a name="puppet_module"></a>
# puppet_module

| Property | Value |
| ---: | :--- |
| Since | [`v0.2.0`](https://github.com/kdhira/ignite/releases/tag/v0.2.0) |
| Dependents | _none_ |
| Dependencies | [`print`](#print) |
| Doc Version | [`1.0.0-alpha`](https://github.com/kdhira/ignite/releases/tag/v1.0.0-alpha) |

## Variables
| Variable | Default Value | Description
| ---: | :---: | :--- |
| `_puppet_module_location` | `"."` | Directory containing the puppet module |
| `_puppet_module_output_dir` | `pkg` | Relative directory to `_puppet_module_location` where the puppet module artifact is built to |
| `_puppet_module_file` | | Name of the built puppet module artifact |

## Functions
| Function | Description |
| ---: | :--- |
| `_puppet_module_build` | Build the puppet module |
| `_puppet_module_validate` | Do pre-build validation. Default implementation is empty, can be extended |

<a name="reactor"></a>
# reactor

| Property | Value |
| ---: | :--- |
| Since | [`v0.2.0`](https://github.com/kdhira/ignite/releases/tag/v0.2.0) |
| Dependents | _none_ |
| Dependencies | [`deployable`](#deployable) |
| Doc Version | [`1.0.0-alpha`](https://github.com/kdhira/ignite/releases/tag/v1.0.0-alpha) |

`reactor` provides a pipeline interface to Ignite, similar to how the Maven goals and reactor works.

## Functions


<a name="ssh"></a>
# ssh

| Property | Value |
| ---: | :--- |
| Since | [`v0.2.0`](https://github.com/kdhira/ignite/releases/tag/v0.2.0) |
| Dependents | _none_ |
| Dependencies | [`print`](#print) |
| Doc Version | [`1.0.0-alpha`](https://github.com/kdhira/ignite/releases/tag/v1.0.0-alpha) |

## Variables
| Variable | Default Value | Description
| ---: | :---: | :--- |
| `_ssh_hosts` | `()` | List of hosts to use in `ssh` module functions |
| `_ssh_push_files` | `()` | List of files to push in `ssh -> ssh_push` function |
| `_ssh_execute_sudo` | `false` | Whether to execute remote commands as root |
| `_ssh_execute_command` | `":"` | Command to execute on the remote hosts, defaults to the noop `:` command |
| `_ssh_execute_continue_on_error` | `false` | Whether to continue with other hosts if a remote command on a host fails |

## Functions
| Function | Description |
| ---: | :--- |
| `ssh_push` | Push the files defined in `ssh -> _ssh_push_files` to the hosts defined in `ssh -> _ssh_hosts` |
| `ssh_execute` | Execute the command defined in `ssh -> _ssh_execute_command` on the hosts defined in `ssh -> _ssh_hosts`. See also <ul><li>`ssh -> _ssh_execute_sudo`</li><li>`ssh ->_ssh_execute_continue_on_error`</li><ul> |

<a name="sudo"></a>
# sudo

| Property | Value |
| ---: | :--- |
| Since | [`v0.2.0`](https://github.com/kdhira/ignite/releases/tag/v0.2.0) |
| Dependents | _none_ |
| Dependencies | _none_ |
| Doc Version | [`1.0.0-alpha`](https://github.com/kdhira/ignite/releases/tag/v1.0.0-alpha) |

`sudo` provides some useful utilities for `sudo` related operations

## Functions
| Function | Description |
| ---: | :--- |
| `require_sudo` | Checks if application is in a `sudo` state, and stops if not |
