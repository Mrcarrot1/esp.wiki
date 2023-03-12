The esp package format is fairly simple and is based on [KON](https://github.com/Mrcarrot1/KarrotObjectNotation/wiki).

An example package(taken from esp-latest.esp):
```
//esp rolling-alpha
//Information for esp package manager.
ESP_PACKAGE
{
    name = esp
    description = esp package manager.
    type = Git //Can be Git, Tarball, or Other
    version = rolling-alpha
    cloneURL = https:\//github.com/Mrcarrot1/esp.git
    updateURL = https:\//raw.githubusercontent.com/Mrcarrot1/esp/main/esp-latest.esp
    BUILD_COMMANDS
    [
        make -j $THREADS
    ]
    INSTALL_COMMANDS
    [
        sudo make install-esp
        esp alert An updated version of esp has been installed to a temporary location.
        esp alert Please run esp-update as root to install it.
    ]
    UNINSTALL_COMMANDS
    [
        esp no-yes Are you sure? Continuing will remove esp.
        esp uninstall *
        esp alert esp is not able to uninstall itself.
        esp alert Run esp-uninstall as root to remove it.
    ]
}
```
This is a basic git package. The top two lines, while not necessary for the package manager, inform a human reader of the package's contents. You may also wish to include information about the author or maintainer of the package.

# `name`
The package's name, preferably a lowercase string. Whitespace characters are highly discouraged in package names. Be sure to give the package a fairly unique name, as it may otherwise conflict with or be installed on top of other packages.

# `description`
The package's human-readable description. Preferably a single sentence that does not mention the package name.

# `type`
The type of package. Currently the only supported package type is `Git`, but more will be coming in the future.

# `version`
The package version. Supported values are `rolling` or a three-part version number(e.g. 1.0.2), optionally followed by `-<prerelease label>`. In determining which version of a package is newer, reverse alphabetical sorting of prerelease labels will be used. Rolling-release versions will always install on top of other versions.

# `updateURL`
A URL from which to download an updated version of this file, in case the package's install process changes.

# `cloneURL`
The URL from which to clone the package repository(specific to Git packages).

# `BUILD_COMMANDS`
The bash commands to run to build the package. These should include the necessary steps to compile the binary(if applicable) and are not required, as a build may not be necessary for all packages(for example those that are shell scripts). Commands will by default be run at `~/.cache/esp/pkg/<package name>`, which is the location in which esp clones the package repository. Commands are not run in the same shell session. Some [built-in esp commands and variables](esp-Built-in-Build-and-Install-Commands-and-Variables) exist.

# `INSTALL_COMMANDS`
The bash commands to run to install the package. These will be run after the build commands(if applicable) and should contain the steps necessary to install the package to its final location. Commands do not have root access by default and must be prefixed with `sudo` to gain it.

# `UNINSTALL_COMMANDS`
The bash commands to run to uninstall the package. These should remove any package files in protected system directories such as `/usr/bin` and `/usr/local`. They are by default run at the directory esp is started from. Commands do not have root access by default and must be prefixed with `sudo` to gain it.