# Welcome to the shellm wiki!
Here are some steps to get started.

1. [Download](Home#download)
- [Installation](Home#installation)
- [Quick concept](Home#quick-concept)
- [Configuration](Home#configuration)
- [Basic usage](Home#basic-usage)
- [Example](Home#example)

---

Advanced usage

- WIP

---

Comprehensive documentation

- [shellm command](Compdoc#shellm)
- [shellm subcommands](Compdoc#shellm-subcommands)
  - [daemon](Compdoc#daemon)
  - [debug](Compdoc#debug)
  - [delete](Compdoc#delete)
  - [init](Compdoc#init)
  - [install-requirements](Compdoc#install-requirements)
  - [load](Compdoc#load)
  - [modify](Compdoc#modify)
  - [new](Compdoc#new)
  - [rename](Compdoc#rename)
  - [run](Compdoc#run)

# Download
For now shellm is only on GitHub:

`git clone https://github.com/Pawamoy/shellm.git ~/.shellm`

# Installation
Shellm does not need to be installed: once you cloned it, you just have to
source it from your `.bashrc` or other similar shell entry points.

```bash
# at the end of .bashrc
. ~/.shellm/init.sh
```

# Quick concept
The purpose of shellm is to help you manage your scripts easily. To do so,
it will create a skeleton folder for you to put all your shell stuff:
scripts, functions, aliases, environment variables, etc.

The folder will look like that (replacing USER with your username):

```
shellm-USER
├── bin/
├── data/
├── lib/
├── man/
└── profile
```

Your scripts will go to `bin` while your libraries will go to `lib`. Man pages
will go to `man`, and if your scripts use disk space to manipulate data, these
data will be stored in the `data` folder.
The goal is that you can bring on a USB key or clone your folder on a new
computer/host in an instant, and play through the command line as if you were
at home.

The `profile` file is like your `.bashrc`, but for shellm: it
tells what libraries you want to load at each terminal startup. It's a simple
shell script like the following:

```bash
include "env/hello.sh"
```

This profile would just source the file `shellm-USER/lib/env/hello.sh` into
your shell environment. You can customize it at your wish, as well as create
other profiles. You will then be able to load a specific profile with
`shellm load PROFILE`. You can find more information on profiles in the
[comprehensive documentation](Compdoc)

Shellm provides a simple C-like include feature for libraries. When you write a
library file, just surround the contents with something like:

```bash
if ndef __SOMETHING_SH; then
define __SOMETHING_SH

# contents

fi # __SOMETHING_SH
```

This will ensure that you do not dive in an infinite loop of inclusion.
Then, in a script, you will be able to include the previous contents with a
simple line: `include something.sh`. Your interactive shell will be kept clean,
as your scripts run into subprocesses.

# Configuration
No configuration is needed. You can start using shellm without changing
anything. However, some libraries functionalities can be modified with
environment variables. More information in the
[comprehensive documentation](Compdoc).

# Basic usage
Shellm provides a command named `shellm`, as well as subcommands. You can call
them with `shellm SUBCOMMAND [ARGS]`. If shellm can find a command named
shellm-SUBCOMMAND, it will execute it.

It means that you can add subcommands to shellm by simply declaring a new
function, for example `shellm-do-this`, or adding a script in the path called
`shellm-do-that`, and call them with `shellm do-this` or `shellm do-that`.

Some of the already available subcommands are:
- `debug`: run a script with debug mode. For a better output, you can set your
  PS4 prompt. See an example [here](Compdoc#debug).
- `delete`: delete a file in your `bin` directory.
- `init`: create a new project skeleton.
- `load`: load a specific profile.
- `modify`: open an existing script or library file for edition.
- `new`: create a new script in your `bin` directory from a template,
  open it for modification and make it executable. The script will already be
  accessible on the command line.
- `rename`: rename an existing file in your `bin` directory.
- `run`: run a script by preloading the default profile.

---

See advanced usage and [comprehensive documentation](Compdoc) for more information.
