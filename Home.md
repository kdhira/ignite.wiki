# Contents

- [Setup Guide](#setup-guide)
- [Using the Framework](#using-the-framework)
- [Module Documentation](#module-documentation)
- [Contributing to Ignite](#contributing-to-ignite)

# Setup Guide

## Install Ignite
Adding Ignite to a directory that is seen by your `$PATH` is the best way to install ignite.
This can be done manually, or through the `ignite_setup` script provided:

```shell
./ignite setup install
```

This will create a symlink in your `$HOME/bin` folder (if one exists, and is in your `$PATH`). Otherwise you can set a custom directory to install to with the `--link-location` argument:

```shell
./ignite setup install --link-location <dir>
```

_Note: This custom directory has to be in your `$PATH`_

## Configuration Variables

| Variable | Description |
| ---: | :--- |
| `IGNITE_INSTALLATION` | The directory to the Ignite installation. This shouldn't need to be set, but if you are receiving warnings about incorrect configuration, try manually setting this. |
| `IGNITE_PATH` | Directories to use for script lookup. Entries should be colon (`:`) separated, like the syntax for `$PATH`. Without this defined, Ignite will only search the current working directory and the installation folder. |

## Autocomplete

Script and command autocomplete exists for Ignite. To set this up, you'll need to add to your shell profile:
```shell
source <path_to_ignite>/autocomplete_ignite
```
### Attention: _ZSH_ users

The autocomplete script uses the bash `complete` command, to get it working with zsh, you'll need to add
```
autoload bashcompinit
bashcompinit
```
before the sourcing `autocomplete_ignite`.

# Using the Framework

The basic syntax of an Ignite script execution is as follows:
```shell
ignite <script_name> <command> [command-arguments..]
```
| Argument | Description |
| ---: | :--- |
| `<script_name>` | The name of the Ignite script, where the file `ignite_<script_name>` exists and is either:<ol><li>in the current working directory;</li><li>in a directory seen by `$IGNITE_PATH`;</li><li>in the same directory as the Ignite Installation; or</li><li>in a directory seen by `$PATH`</li></ol>_Note: This is also the order in which Ignite will look for a script._ |
|`<command>` | The command you wish to run, which is specified by `op_<command>` function definition by either: <ol><li>Your script explicitly; or</li><li>Though a module your script imports.</li></ol> |
| `[command-arguments...]` | Arguments for the `<command>` you are executing. May be required, or may be optional depending on the script and command |


# Module Documentation

Module Documentation can be found in the [Modules](Modules) page.

# Contributing to Ignite

Currently contributions are _closed_ to a set list of developers, with the intention of making a public contribution strategy in the future.

Any bugs, improvements, or feature requests can be raised as a [Github issue](https://github.com/kdhira/ignite/issues)
