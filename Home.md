# Welcome to the shellm wiki!

Here are some steps to get started.

1. [Download](Home#download)
- [Installation](Home#installation)
- [Basic usage](Home#basic-usage)
- [Configuration](Home#configuration)

---

Advanced usage

- [Library inclusion](Library-inclusion)
  - [Function libraries](Library-inclusion#function-libraries)
  - [Environment libraries](Library-inclusion#environment-libraries)
- [Writing libraries](Writing-libraries)
  - [Documenting libraries](Writing-libraries#documenting-libraries)
  - [Restricting hosts](Writing-libraries#restricting-hosts)
- [Writing scripts](Writing-scripts)
  - [Documenting scripts](Writing-scripts#documenting-scripts)
  - [Initialization](Writing-scripts#initialization)
  - [Script data](Writing-scripts#script-data)
- [Sensitive data](Sensitive-data)
- [Standalone scripts](Standalone-scripts)

---

More exhaustive documentation

- [Documentation](Documentation)
- [Scripts](Scripts)
- [Libraries](Libraries)

# Download

For now shellm is only on GitHub:

`git clone https://github.com/pawamoy/shellm.git`

# Installation

An installation script is available in the root folder:

```bash
cd shellm
./install.sh
```

It will let you choose how you want to use it (always, or at invocation).
It will also offer to clone your shellm user repository (see the following
section for more details), or create an empty one.

# Basic usage

Once shellm is loaded, some scripts will be available on the command line.
These scripts are:

- `new`: create a new script in your shellm user bin folder from a template,
  open it for modification and make it executable. The script will already be
  accessible on the command line.
- `mod`: open an existing script in your shellm user bin folder for edition.
- `ren`: rename an existing file in your shellm user bin folder.
- `del`: delete an existing file in your shellm user bin folder.
- `dbg`: run a script from your shellm user bin folder in debug mode. For a
  better output, you can set your PS4 prompt. Example:
  `PS4=°\033[01;37m(\033[01;36m${BASH_SOURCE##*/}\033[01;37m:\033[01;34m${LINENO}\033[01;37m):\033[00m${FUNCNAME[0]}>`

# Configuration
