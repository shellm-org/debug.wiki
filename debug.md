## debug
Shell script debugger

- [Usage](#usage)
- [Description](#description)
- [Options](#options)
- [Environment Variables](#environment-variables)

## Usage
- `debug [-tvn] <SCRIPT> [ARGS]`

## Description
Run a script in path with the -x bash option (and more).
You should set the PS4 variable for better output.

## Options
- **`-t`**, **`--test`**:
  Read the script and warn for encountered syntax errors.
  Do not actually run the script.
- **`-v`**, **`--verbose`**:
  Run the script with verbose option.
- **`-n`**, **`--dry-run`**:
  Options test and verbose combined. Validate the syntax
  and print the script to stdout.
- **`-f`**, **`--filter`** *`PATTERN`*:
  Filter out PATTERN from debug output.
- **`-h`**, **`--help`**:
  Print this help and exit.

## Environment Variables
- *`PS4`*:
  Debugger prompt. This is the prefix that bash prepends to
  the current instruction when using -x option.


---
*Wiki page generated with [shellman](https://github.com/pawamoy/shellman).*
