# File Hash Checker

This script checks the integrity of a file by comparing its hash with an expected hash value. It uses the MD5 algorithm to compute the hash and provides color-coded output for easy visual verification.

## Prerequisites

Before using this script, ensure that you have the following:

- Bash shell environment
- The `md5sum` command-line tool (usually pre-installed on most Unix-like systems)
- Terminal with ANSI color support (most modern terminals)

## Features

- **Color-coded output** for instant visual feedback:
  - 🟢 **Green**: Hash verification successful (files match)
  - 🟡 **Yellow**: Mismatch report text
  - 🔴 **Red**: Errors (bad arguments, invalid hash, missing file)
- **Character-level diff**: on a mismatch both hashes are printed diff style, as white text on a dark green background where they match and on a dark red background where they differ, and the number of differing characters is reported
- **`md5sum` argument order**: the hash comes first, then the file, so you can copy a line straight from `md5sum` output
- **Hash format validation**: Ensures MD5 hash is exactly 32 hexadecimal characters
- **Case-insensitive**: an upper case hash is not reported as a mismatch
- **Input validation**: Checks for file existence and proper arguments
- **Pipe friendly**: colors are disabled automatically when the output is not a terminal

The diff uses 256-colour codes so the green and red shades stay dark whatever the terminal theme
does with the basic 8 colours.

## Usage

To run the script, execute the following command:
./md5check <hash> <file>

- `<hash>`: The expected MD5 hash value of the file (32 hexadecimal characters).
- `<file>`: The path to the file you want to check.

The script performs the following validations:
- Both arguments are provided
- The hash is in valid MD5 format (32 hexadecimal characters)
- The file exists

If any validation fails, the script will display an error message and exit with a non-zero status code.

## Exit status

- `0`: the hashes match
- `1`: the hashes do not match, or a validation failed

## Examples

### Successful Hash Verification

When the file hash matches the expected value, the output is displayed in **green**:

```bash
./md5check d41d8cd98f00b204e9800998ecf8427e myfile.txt
```

**Output:**
```
------------
Hashes match
------------
Hash: d41d8cd98f00b204e9800998ecf8427e
```
*(All text displayed in green indicating success)*

### Failed Hash Verification

When the computed hash doesn't match the expected value, the report text is printed in yellow and
both hashes are shown diff style: white text on a dark green background for the matching characters
and on a dark red background for the differing ones, so the mismatch stands out at a glance:

```bash
./md5check ee808a5cae5805c83c60ba11f9207c82 LICENSE
```

**Output:**
```
-------------------
Hashes do not match
-------------------
Expected: ee808a5cae5805c83c60ba11f9207c8[2]
Computed: ee808a5cae5805c83c60ba11f9207c8[a]
1 character differs.
```
*(In the terminal the whole hash is white on a dark green background, except the characters shown here between brackets, which are white on a dark red background)*

### Error Cases

All error messages are displayed in **red**:

**Invalid hash format:**
```bash
./md5check invalidhash myfile.txt
```
**Output:** `Error: Invalid MD5 hash format.` *(in red)*

**Arguments in the old order:**
```bash
./md5check myfile.txt d41d8cd98f00b204e9800998ecf8427e
```
**Output:**
```
Error: Invalid MD5 hash format.
The arguments look swapped. Did you mean:
  md5check d41d8cd98f00b204e9800998ecf8427e myfile.txt
```

**File doesn't exist:**
```bash
./md5check d41d8cd98f00b204e9800998ecf8427e nonexistent.txt
```
**Output:** `The file 'nonexistent.txt' does not exist.` *(in red)*

**Missing arguments:**
```bash
./md5check myfile.txt
```
**Output:** `Missing hash or file in the command.` *(in red)*

## License

This script is released under the MIT License. Feel free to modify and distribute it as needed.
