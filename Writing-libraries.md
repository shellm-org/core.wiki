TODO

# Documenting libraries

# Restricting hosts

Lines of code in your library files can be restricted to work only on some hosts.

- [Problem](#problem)
- [Solution with `case`](#solution-with-case)
  - [Limitations](#limitations-of-case)
- [Solution with shellm](#here-is-what-shellm-brings)
  - [How it works](#how-it-works)
  - [Limitations](#limitations)

## Problem

We usually have more than one machine on which we use a terminal. It can be
a computer at home, a laptop, a computer at work, or remote servers. All
these machines have different configurations: folder structure, available
programs, admin privilege... And your shell environment at home might not
match the needs of your environment at work. Some aliases or environment
variables might be different according to the host.

## Solution with `case`

An easy solution would be to use `case` in your aliases or variables definition.

```bash
case $HOSTNAME in
  host1) alias just_for_host1=... ;;
  host2) alias just_for_host2=... ;;
esac

alias global=...
```

### Limitations of `case`

But this would quickly get to not be powerful enough: what if some aliases
live on two hosts and not the others? Three hosts and not the others?

```bash
case $HOSTNAME in
  host1) alias just_for_host1=... ;;
  host2) alias just_for_host2=... ;;
  host3) alias just_for_host3=... ;;
esac

case $HOSTNAME in
  host1|host2) alias for_host1_and2=... ;;
esac

case $HOSTNAME in
  host2|host3) alias well_you_got_it=... ;;
esac

case $HOSTNAME in
  host1|host3)
    alias is_it_already_sourced=...
    alias what_was_i_doin_again=...
  ;;
esac

case $HOSTNAME in
  host1|host2|host3) alias all_except_host4=... ;;
esac

alias global=...
```

You could of course do it with `if` statements (or something else)
but it would be as painful to write and maintain.

## Solution with shellm

(using shellman's documentation tags)

```bash
alias just_for_host1=... ## \host host1
alias just_for_host2=... ## \host host2
alias global=...
alias for_host2_and3=...  ## \host host2, host3
# order is important in the following:
MY_VAR=this_on_all_hosts
MY_VAR=something_on_host1 ## \host host1
MY_VAR=something_else_on_host2 ## \host host2
```

Easy right?

### How it works

The library inclusion system filters files according to the current
host name and the `host` documentation tags found, then outputs the
result in a temporary file and source it.
The filtering is done using `grep`, `sort` and `cut`.

### Limitations

- Currently, there is no way to tell "all the hosts except this one". You will
  have to explicitly list all valid hosts after the `host` documentation tag.
- The `host` documentation tag works only for the current line. There is no way
  to use it above a block of instructions with many lines. But you can still
  write the block in another file and source it while having a host tag!
- It has no effect in scripts. Host filter is activated by the [`include`](Library-inclusion)
  function, therefore you can only use it in shell libraries.
