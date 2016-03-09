Documentation of your scripts and libraries is achieved
thanks to shellman, the documentation system of shellm.

- [Syntax](#syntax)
- [Tags](#tags)
- [Example](#example)

## Syntax

Adding documentation is done by using two sharp characters: `##`.
It will naturally be seen as comments in your scripts or library files,
and understood as documentation by shellm. Using two sharps also let you
write normal comments with only one sharp, and distinguish both.

```bash
echo "This line is executed"
# This line is a normal comment
## This line is a documentation line
echo "This instruction also has..." ## documentation
echo "But this one does not" # Comment with ignored ## documentation
## And you still can literally write ## in a documentation line
```

## Tags

Tags give information about the type of documentation you write. Tags start
with an at  `@` or a backslash `\`. The `@` or `\` must be at the beginning of the documentation line to take effect:

```bash
echo "instruction 1" ## \tag content (this doc line is recognized as 'tag')
echo "instruction 2" ## content @tag (this doc line is recognized as simple text)
```

Tags have two properties:

- **multi-line**, meaning that you can use multiple lines for the tag contents.
  The multi-line contents stop at the first line that does not begin with `##`.
  Therefore, multi-line tags can not be used at the end of lines (after instructions). Besides, content is concatenated (new lines are ignored), except
  for empty documentation line.

```bash
## \multi This is a multi-line tag.
## This line is part of the content of the 'multi' tag.
## New lines are ignored (text is concatenated), unless you add
## empty documentation lines, like the following:
##
## This empty line will be considered as what it is: an empty line.
## The contents stop when the next line does not begin with ##.

## This documentation line will be ignored because it has no tag attached.
```

- **multiple**, meaning that you can use the tag several times in the file.
  When using a **non-multiple** tag many times, the last occurrence is saved,
  and the previous ones are ignored.

```bash
## \many Occurrence 1 is OK.
## \many Occurrence 2 is OK.

## \single Occurrence 1 is lost.
## \single Because occurrence 2 overwrites it.
```

The available tags with their properties are listed below, in the alphabetical order.
In the descriptions, *script* indicates a shell script or a shell library file.

Tag        | Multi-line | Multiple | Description
---------- | ---------- | -------- | -----------
`author`   |            | ✓        | The author of the script.
`brief`    |            |          | The one-line description for the script, or for a function.
`date`     |            |          | The date of the first release of the script.
`depends`  |            |          | The dependencies to other files.
`desc`     | ✓          |          | The multi-line description of the script.
`echo`     | ✓          | ✓        | For a function: what is printed on stdout.
`env`      | ✓          | ✓        | The environment variables affected by the script.
`example`  | ✓          | ✓        | An example of usage.
`exit`     | ✓          | ✓        | Information about the exit status code.
`file`     |            |          | The name of the script. It must match the file name.
`files`    | ✓          | ✓        | The files affected by the script.
`fn`       |            | ✓        | A function prototype.
`host`     |            | ✓        | The line is only sourced on given host. See [Hosts](Hosts).
`issue`    | ✓          | ✓        | A note about a known issue.
`license`  |            |          | The license under which the script is released.
`note`     | ✓          | ✓        | A note to the documentation readers.
`option`   | ✓          | ✓        | A script option.
`package`  |            |          | The dependencies to external programs.
`param`    |            | ✓        | A function option.
`pre`      |            | ✓        | A function precondition.
`return`   |            | ✓        | A function return code and explanation.
`section`  |            | ✓        | A tag to define a custom section.
`seealso`  |            | ✓        | A reference to another function or script.
`synopsis` | ✓          |          | The synopsis of the script.
`todo`     | ✓          | ✓        | A TODO note to the potential developers reading documentation.
`version`  |            |          | The version of the script.

## Example

As an example, look at the code of the script [shellman](https://github.com/pawamoy/shellm/blob/master/bin/shellman)!
