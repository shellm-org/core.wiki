# Welcome to the shellm wiki!

Here are some steps to get started.

1. [Download](Home#download)
- [Installation](Home#installation)
- [Quick concept](Home#quick-concept)
- [Configuration](Home#configuration)
- [Basic usage](Home#basic-usage)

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

# Download

For now shellm is only on GitHub:

`git clone https://github.com/Pawamoy/shellm.git`

# Installation

An installation script is available in the root folder:

```bash
cd shellm
./install.sh
```
It will simply install its dependencies
(like [shellman](https://github.com/Pawamoy/shellman)),
and let you choose how you want to use it (at startup/invocation).
It will also offer to clone your shellm user repository (see the following
section for more details), or create an empty one.

# Quick concept

The purpose of shellm is to help you manage your scripts easily. A directory
within the shellm tree will be accessible by the PATH, this is where your
scripts will be stored. Then, simple commands will let you create, open, rename,
delete and debug the scripts in this directory. We will call this directory
"shellm user directory" or "shellm user repository".

The goal is that you can bring on a USB or clone your working environment on a
new computer/host in an instant, and play through the command line as if you
were at home! All your stuff, scripts, functions, aliases, environment
variables, will be in same place. You just have to make a git repo of it, and
voilà, you just synchronized all your working environments across your machines!

Not only shellm will help you manage and sync your environment, it will also
help you write your scripts and functions libraries. Indeed, it provides a
simple C-like include feature. When you write a library, just surround the
content with something like:

```bash
if ndef __SOMETHING_SH; then
define __SOMETHING_SH

# content

fi # __SOMETHING_SH
```

This will ensure that you do not dive in an infinite loop of inclusion.
Then, in a script, you will be able to include the previous content with a
simple line: `include something.sh`. Your interactive shell will be kept clean,
as your scripts run into subprocesses.

Another benefit of shellm is that you will no longer have to write things in
your shell configuration file (`.bashrc` for example). The only thing you will
have to do at shell start is to declare shellm's location and load it!
All the rest will be sourced from another file within shellm itself. Of course,
you are not forced to do so and can do things your own way.


# Configuration

No configuration needed! You can just start using it without changing anything.
You just have to load shellm in your interactive shell, so your scripts have
access to the library functions: `ndef`, `define` and `include`. As said in
the installation section, when you install shellm, it will offer to write two
lines in your bashrc to source it, or to print an alias that you can copy
somewhere.

The main entry point of shellm will be in your shellm "user" directory:
`shellmrc`.

```
shellm
├── bin
├── install.sh
├── lib
├── LICENSE
├── man
├── usr
└── usr-template
    ├── bin
    ├── data
    ├── lib
    │   └── env
    ├── man
    ├── README.md
    └── shellmrc
```

If you don't already have a shellm user repository, it will be created from a
template at installation. `usr-template` will be copied as `usr`. Your scripts
will be located in `usr/bin` and your libraries in `usr/lib`. Your environment
will be by default in `usr/lib/env`, so you can include it like any library, but
this is not mandatory and you can place it somewhere else.

In fact, the configuration is all yours. Just edit the following default
`shellmrc` to do exactly what you want at shell startup.

```bash
# Path variables ---------------------------------------------------------------
if ! echo "${PATH}" | grep -q "${shellm}"; then
  export PATH="${shellm}/usr/bin:${shellm}/bin:${PATH}"
fi

MANPATH="${shellm}/usr/man:${shellm}/man:"
export LIBPATH="${shellm}/usr/lib:${shellm}/lib"

# Core libraries ---------------------------------------------------------------
. "${shellm}/lib/core/include.sh"
#include "core/shellman.sh"

# User environment -------------------------------------------------------------
#include "env/something.sh"
```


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
