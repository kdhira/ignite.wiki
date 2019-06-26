# Modules

| Name | Description |
| ---: | :--- |
| [`arguments`](#arguments) | Command argument handler |
| [`colors`](#colors) | Pre-defined variables for terminal colors |
| [`commands`](#commands) | Resolves the available commands for a script |
| [`deployable`](#deployable) | A deployable preset configuration for [`reactor`](#reactor) |
| [`import`](#import) | Module and script importer, used to load all other modules and script resolution |
| [`print`](#print) | Terminal logging functionality |
| [`puppet`](#puppet) | Puppet module builder integration |
| [`reactor`](#reactor) | Dependency and pipeline management in deployment processes |
| [`ssh`](#ssh) | SSH remote commands |
| [`sudo`](#sudo) | sudo related actions/tests |

| Usage | Description |
| ---: | :--- |
| <a id="_usage_required">Required</a> | Must be implemented by dependent modules or implementing scripts |
| <a id="_usage_overridable">Overridable</a> | Value can be overridden by dependent modules or implementing scripts |
| <a id="_usage_readonly">Read Only</a> | Should not be changed by dependent modules or implementing scripts, but can be called |
| <a id="_usage_output">Output Variable</a> | Set through the execution of a function |

&nbsp;
*__Last Updated__: `v1.0.0`*

---

# Arguments

__Location__: [`modules/arguments`](https://github.com/kdhira/ignite/blob/stable/modules/arguments) \
__Since__: [`v0.2.0`](https://github.com/kdhira/ignite/releases/tag/v0.2.0) \
__Dependencies__: _None_ \
__Dependents__: _None_

## Function: <a id="arguments-arguments_parse">`arguments_parse`</a>
__Usage__: [Read Only](#_usage_readonly) \
__Input__: _Explicit_ - `arguments_parse [arguments...]` \
__Output__: _Implicit_ - [`_arguments_switchless`](#arguments-_arguments_switchless); _variables defined in [`arguments_config`](#arguments-arguments_config)_ \
__Description__: \
Using the configuration defined as [`arguments_config`](#arguments-arguments_config), process each of the arguments in `[arguments...]`. \
__See also__:
- [`arguments_config`](#arguments-arguments_config) for the different ways to parse arguments

### Examples
With this definition:
```shell
argument_config=(
    "var1 test_var 1"
)
```
and the command line arguments `--var1 hello_there`, executing `arguments_parse $@` will yield
```
test_var = 1
```


## Variable: <a id="arguments-arguments_config">`arguments_config`</a>
__Type__: _list_ \
__Usage__: [Required](#_usage_required) \
__Description__: \
List of the defined arguments. An argument can be registered by appending a string in the format `"<switch> <output_var> <consume_count>"` where
- `<switch>` is the name of the argument to register
- `<output_var>` is the variable to save to
- `<consume_count>` is the number of future arguments to consume, and save to `<output_var>`:
    - `0` for boolean argument
    - `1` for single value argument
    -  \> `1` for multi-variable argument (saved as a list)
    - `-1` to consume the rest of the arguments

### Examples
With this definition:
```shell
argument_config=(
    "clean-install clean_install 0"
    "output-file file 1"
    "csv-pair csvs 2"
    "character-names names -1"
)
```
__Example 1__: \
Entering command line arguments of `--csv-pair 1.csv 2.csv --no-clean-install --output-file final.txt --character-names Kevin Jim John` will set
```
clean_install = false
output-file = "final.txt"
csvs = ("1.csv" "2.csv")
names = ("Kevin" "Jim" "John")
```
__Example 2__: \
Entering command line arguments of `--csv-pair 1.csv --clean-install --character-names Kevin Jim John --output-file final.txt` will set
```
csvs = ("1.csv" "--clean-install")
names = ("Kevin" "Jim" "John" "--output-file" "final.txt")
```

## Variable: <a id="arguments-_arguments_switchless">`_arguments_switchless`</a>
__Type__: _list_ \
__Usage__: [Read Only](#_usage_readonly); [Output Variable](#_usage_output) \
__Description__: \
A list of unmatched arguments in the case of [`_arguments_allow_switchless=true`](#arguments-_arguments_allow_switchless) after the execution of [`arguments_parse`](#arguments-arguments_parse) \
__See also__:
- [`arguments_parse`](#arguments-arguments_parse)

## Variable: <a id="arguments-_arguments_allow_switchless">`_arguments_allow_switchless`</a>
__Type__: _boolean_ \
__Usage__: [Overridable](#_usage_overridable) \
__Default Value__: `false` \
__Description__: \
Determine whether to save any non matching arguments.
- If `true` non-matching arguments are saved to [`_arguments_switchless`](#arguments-_arguments_switchless) (as a list).
- If `false`, any argument not defined in [`arguments_config`](#arguments-arguments_config) will cause an error

### Examples
With this definition:
```shell
_arguments_allow_switchless=true
argument_config=(
    "clean-install clean_install 0"
    "output-file file 1"
    "csv-pair csvs 2"
    "character-names names -1"
)
```
Entering command line arguments of `--csv-pair 1.csv 2.csv --clean-install --output-file final.txt --character-names Kevin Jim John google.com 555-1234` will set
```
clean_install = false
output-file = "final.txt"
csvs = ("1.csv" "2.csv")
names = ("Kevin" "Jim" "John")

_arguments_switchless = ("google.com" "555-1234")
```

[&uarr; Back to Module List](#modules)

---

# Colors

__Location__: [`modules/colors`](https://github.com/kdhira/ignite/blob/stable/modules/colors) \
__Since__: [`v0.2.0`](https://github.com/kdhira/ignite/releases/tag/v0.2.0) \
__Dependencies__: _None_ \
__Dependents__: [`print`](#print)

`colors` simply defines some variables that expresses the different terminal colours.

## Variables
| Variable | Default Value | Description |
| ---: | :---: | :--- |
| <a id="colors-CLRT">`CLRT`</a> | `\033[0m` | Clear any text formatting |
| <a id="colors-BOLDT">`BOLDT`</a> | `\033[1m` | Bold text |
| <a id="colors-BLACK_FG">`BLACK_FG`</a> | `\033[30m` | Set text color to black |
| <a id="colors-RED_FG">`RED_FG`</a> | `\033[31m` | Set text color to red |
| <a id="colors-GREEN_FG">`GREEN_FG`</a> | `\033[32m` | Set text color to green |
| <a id="colors-YELLOW_FG">`YELLOW_FG`</a> | `\033[33m` | Set text color to yellow |
| <a id="colors-BLUE_FG">`BLUE_FG`</a> | `\033[34m` | Set text color to blue |
| <a id="colors-MAGENTA_FG">`MAGENTA_FG`</a> | `\033[35m` | Set text color to magenta |
| <a id="colors-CYAN_FG">`CYAN_FG`</a> | `\033[36m` | Set text color to cyan |
| <a id="colors-WHITE_FG">`WHITE_FG`</a> | `\033[37m` | Set text color to white |
| <a id="colors-BLACK_BG">`BLACK_BG`</a> | `\033[40m` | Set background color to black |
| <a id="colors-RED_BG">`RED_BG`</a> | `\033[41m` | Set background color to red |
| <a id="colors-GREEN_BG">`GREEN_BG`</a> | `\033[42m` | Set background color to green |
| <a id="colors-YELLOW_BG">`YELLOW_BG`</a> | `\033[43m` | Set background color to yellow |
| <a id="colors-BLUE_BG">`BLUE_BG`</a> | `\033[44m` | Set background color to blue |
| <a id="colors-MAGENTA_BG">`MAGENTA_BG`</a> | `\033[45m` | Set background color to magenta |
| <a id="colors-CYAN_BG">`CYAN_BG`</a> | `\033[46m` | Set background color to cyan |
| <a id="colors-WHITE_BG">`WHITE_BG`</a> | `\033[47m` | Set background color to white |

Use these as standard bash variables in `echo` calls, or use the [`print`](#print) module for predefined color printing functions.

[&uarr; Back to Module List](#modules)

---

# Commands

__Location__: [`modules/commands`](https://github.com/kdhira/ignite/blob/stable/modules/commands) \
__Since__: [`v0.2.0`](https://github.com/kdhira/ignite/releases/tag/v0.2.0) \
__Dependencies__: _None_ \
__Dependents__: _None_

`commands` provides the utility to lookup the what is executable from a Ignite script (ie the implemented commands).

_Note: This module is imported by default._

## Command: <a id="commands-op_commands">`op_commands`</a>
__Usage__: [Overridable](#_usage_overridable) \
__Description__: \
List the commands that are available to execute, denoted by the `op_` prefix. Default implementation is simply a call to [`_commands_get`](#commands-_commands_get)

## Function: <a id="commands-_commands_get">`_commands_get`</a>
__Usage__: [Read Only](#_usage_readonly) \
__Input__: _None_ \
__Output__: _Explicit_ - The names of the commands that exist (`{ <name> : op_<name> defined }`) \
__Description__: \
Retrieve all of the commands that can be executed. A command is defined by a function with the `op_` prefix, for example if an `install` command exists, then there will be a `op_install` function defined in either the execution script, or any of the modules it imports (and vice versa).

[&uarr; Back to Module List](#modules)

---

# Import

__Location__: [`modules/import`](https://github.com/kdhira/ignite/blob/stable/modules/import) \
__Since__: [`v0.2.0`](https://github.com/kdhira/ignite/releases/tag/v0.2.0) \
__Dependencies__: _None_ \
__Dependents__: _None_

`import` is an internally used module that handles module resolution and importing, as well as script resolution.

_Note: This module is imported by default._

## Function: <a id="import-import_module">`import_module <module>`</a>
__Usage__: [Read Only](#_usage_readonly) \
__Input__: _Explicit_ `import_module <module_name>` \
__Output__: _None_
__Description__: \
Import a module. The search precedence of a module called `<module_name>` is as follows:
1. The `modules/` sub-directory to the current working directory
2. The `modules/` sub-directory to a directory seen by `$IGNITE_PATH`
3. The `modules/` sub-directory of the Ignite Installation

[&uarr; Back to Module List](#modules)

---

# Print

__Location__: [`modules/print`](https://github.com/kdhira/ignite/blob/stable/modules/print) \
__Since__: [`v0.2.0`](https://github.com/kdhira/ignite/releases/tag/v0.2.0) \
__Dependencies__: [`color`](#color) \
__Dependents__: [`puppet_module`](#puppet_module), [`ssh`](#ssh)

`print` is essentially a wrapper around `echo` which colorizing terminal output.

## Function: <a id="print-print_info">`print_info`</a>
__Usage__: [Read Only](#_usage_readonly) \
__Input__: _Explicit_ - `print_info <message>` \
__Output__: _Explicit_ - The printed string with color \
__Description__: \
Print `<message>` coloured cyan ([`colors#CYAN_FG`](#colors-CYAN_FG))

## Function: <a id="print-print_success">`print_success`</a>
__Usage__: [Read Only](#_usage_readonly) \
__Input__: _Explicit_ - `print_success <message>` \
__Output__: _Explicit_ - The printed string with color \
__Description__: \
Print `<message>` coloured green ([`colors#GREEN_FG`](#colors-GREEN_FG))

## Function: <a id="print-print_warning">`print_warning`</a>
__Usage__: [Read Only](#_usage_readonly) \
__Input__: _Explicit_ - `print_warning <message>` \
__Output__: _Explicit_ - The printed string with color \
__Description__: \
Print `<message>` coloured yellow ([`colors#YELLOW_FG`](#colors-YELLOW_FG))

## Function: <a id="print-print_error">`print_error`</a>
__Usage__: [Read Only](#_usage_readonly) \
__Input__: _Explicit_ - `print_error <message>` \
__Output__: _Explicit_ - The printed string with color \
__Description__: \
Print `<message>` coloured red ([`colors#RED_FG`](#colors-RED_FG))

## Function: <a id="print-print_custom">`print_custom`</a>
__Usage__: [Read Only](#_usage_readonly) \
__Input__: _Explicit_ - `print_custom <message>` \
__Output__: _Explicit_ - The printed string with color \
__Description__: \
Print `<message>` (no new line)

[&uarr; Back to Module List](#modules)

---

# Puppet

__Location__: [`modules/puppet`](https://github.com/kdhira/ignite/blob/stable/modules/puppet) \
__Since__: [`v0.2.0`](https://github.com/kdhira/ignite/releases/tag/v0.2.0) \
__Dependencies__: [`print`](#print) \
__Dependents__: _None_

## Variable: `_puppet_module_location`
__Type__: _string_ \
__Usage__: [Overridable](#_usage_overridable) \
__Default Value__: `.` \
__Description__: \
Directory containing the puppet module

## Variable: `_puppet_module_output_dir`
__Type__: _string_ \
__Usage__: [Overridable](#_usage_overridable) \
__Default Value__: `pkg` \
__Description__: \
Relative directory to `_puppet_module_location` where the puppet module artifact is built to

## Variable: `_puppet_module_file`
__Type__: _string_ \
__Usage__: [Required](#_usage_required) \
__Description__: \
Name of the built puppet module artifact

## Function: `_puppet_module_build`
__Usage__: [Read Only](#_usage_readonly) \
__Input__: _None_ \
__Output__: _None_ \
__Description__: \
Build the puppet module

## Function: `_puppet_module_validate`
__Usage__: [Overridable](#_usage_overridable) \
__Input__: _None_ \
__Output__: _None_ \
__Description__: \
Do pre-build validation. Default implementation is empty, can be extended

[&uarr; Back to Module List](#modules)

---

# Reactor

__Location__: [`modules/reactor`](https://github.com/kdhira/ignite/blob/stable/modules/reactor) \
__Since__: [`v0.2.0`](https://github.com/kdhira/ignite/releases/tag/v0.2.0) \
__Dependencies__: [`deployable`](#deployable) \
__Dependents__: _None_

`reactor` provides a pipeline interface to Ignite, similar to how the Maven goals and reactor work.

## Variable: `_reactor_tasks`
__Type__: _list_ \
__Usage__: [Required](#_usage_required) \
__Description__: \
The list of the different tasks to register. For each task `<task>`, a accompanying `reactor_<task>` will need to be defined to hold the execution code the task.

### Example

The following:
```shell
_reactor_tasks=(
    "clean"
    "build"
    "deploy"
)
```
defines three tasks _clean_, _build_, and _deploy_ and can be accessed from `ignite <script> clean`, `ignite <script> build` and `ignite <script> deploy`, respectively


## Variable: `_reactor_chain`
__Type__: _list_ \
__Usage__: [Required](#_usage_required) \
__Description__: \
The list of registered dependencies between tasks (defined in `_reactor_tasks`). Each entry in the list must be a two word string in the format `"<task> <dependency_task>"`

### Example

The following:
```shell
_reactor_tasks=(
    "clean"
    "build"
    "deploy"
)
_reactor_chain=(
    "build clean"
    "deploy build"
)
```
defines _clean_ a dependency to _build_, and _build_ a dependency to _deploy_. This means calling `ignite <script> build` will require the execution (and successful completion) of _clean_ before the _build_ task can run. Additionally for _deploy_, _build_ will need to be successful (and transitively, _clean_) before _deploy_ can run in a call to `ignite <script> deploy`.

## Variable: `_reactor_skip_list`
__Type__: _list_ \
__Usage__: [Overridable](#_usage_overridable)  \
__Default Value__: `()` \
__Description__: \
The list of tasks to skip when running a graph of tasks. When the reactor resolves the dependencies of a task though looking at `_reactor_chain`, if it finds a task that is a dependency that it should run but is also contained in `_reactor_skip_list`, then it will skip the execution of said task (and transitively its dependencies). This is useful if you want to continue a pipeline from a certain point.

Note: If you are also using the `arguments` module, the reactor module will auto-inject a argument_config of `"x _reactor_skip_list 1"` which means using a `-x <task>` command argument will add `<task>` to the skip list.


## Function: `initialize_reactor`
__Usage__: [Read Only](#_usage_readonly) \
__Input__: _None_ \
__Output__: _Implicit_ - _see description_ \
__Description__: \
Given the current reactor configuration (as defined by `_reactor_tasks` and `_reactor_chain`) initialise the reactor dependency system. This defines a __command__ for all _tasks_ defined in `_reactor_tasks`.

This should be called outside of any function call, following the configuration of the module.

### Example

```shell
import_module reactor
_reactor_tasks=(
    "clean"
    "build"
    "deploy"
)
_reactor_chain=(
    "build clean"
    "deploy build"
)
initialize_reactor
```

## Function: `_reactor_start`
__Usage__: [Overridable](#_usage_overridable) \
__Input__: _None_ \
__Output__: _None_ \
__Description__: \
Hook function that starts the reactor. Here is a good place to do any argument parsing, preparation before the reactor starts executing tasks. Shouldn't be called directly, the framework calls this automatically when needed. Default implementation is empty.


[&uarr; Back to Module List](#modules)

---

# SSH

__Location__: [`modules/ssh`](https://github.com/kdhira/ignite/blob/stable/modules/ssh) \
__Since__: [`v0.2.0`](https://github.com/kdhira/ignite/releases/tag/v0.2.0) \
__Dependencies__: [`print`](#print) \
__Dependents__: _None_

## Variables

`_ssh_push_files`: \
_Default Value_: `()` \
List of files to push in `ssh -> ssh_push` function

`_ssh_execute_continue_on_error`: \
_Default Value_: `false` \
Whether to continue with other hosts if a remote command on a host fails


## Functions

`ssh_push <hosts...>`: \
Push the files defined in `ssh -> _ssh_push_files` to each of `<hosts...>`

`ssh_execute <command> <hosts...>`: \
Execute the command defined in `ssh -> _ssh_execute_command` on the hosts defined in `ssh -> _ssh_hosts`. See also
- `ssh ->_ssh_execute_continue_on_error`

[&uarr; Back to Module List](#modules)

---

# Sudo

__Location__: [`modules/sudo`](https://github.com/kdhira/ignite/blob/stable/modules/sudo) \
__Since__: [`v0.2.0`](https://github.com/kdhira/ignite/releases/tag/v0.2.0) \
__Dependencies__: _None_ \
__Dependents__: _None_

`sudo` provides some useful utilities for `sudo` related operations

## Functions

`require_sudo`: \
Checks if application is in a `sudo` state, and stops if not

[&uarr; Back to Module List](#modules)
