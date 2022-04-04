esp contains a number of built-in commands that are used for building and/or installing packages. Additionally, a number of variables may be accessed by these and other commands in the build or install steps.

# Commands
esp built-in commands facilitate certain actions which are not easy to run in a single-line bash command. They can be run by placing `esp <command> [parameters]` in the build or install commands array. They do not exist as subcommands of the `esp` shell command.
### `no-yes`
The `no-yes` command, along with the `yes-no` command, provides a simple way for package maintainers to ask for user confirmation. `no-yes` prints out the specified message, followed by a space and a `[y/N]` prompt, which takes a negative response as the default. Usage: `esp no-yes [message...]`. A negative response terminates the build or install process.

### `yes-no`
The `yes-no` command is similar to the  `no-yes` command, except that it instead prints out a `[Y/n]` prompt, which takes a positive response as the default. Usage: `esp yes-no [message...]`.

### `alert`
The `alert` command provides an easy way for package maintainers to display a message that is easier for the user to notice. It prints out the specified message in blue (in the latest beta, after the rest of the program output), making it more distinctive in most situations. Further options will be available in the future. Usage: `esp alert <message...>`.

# Variables
Variables provide a simple way for developers to obtain certain information about the system that cannot easily be retrieved otherwise. They are used with the same syntax as environment variables: `$<variable name>`. esp scans the command for variables, and, if a built-in esp variable with that name doesn't exist, it checks for an environment variable instead. If neither exist, it aborts the build or installation process.
### `THREADS`
Corresponds to the number of CPU threads available, as retrieved from `Environment.ProcessorCount`.