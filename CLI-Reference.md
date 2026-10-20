```
cfweaver [<InputFileName>]
    [-o|--output <OutputFileName>]
    [-f|--format <OutputFormat>]
    [--check]
```

### Arguments

`InputFileName`

_Required._ The relative or absolute path to the input file containing the control flow state diagram. This file must exist.

### Options

`OutputFileName`

_Required_ unless `--check` is given. The relative or absolute path to the output file, or `-` to write the output to standard output. If the directory or file doesn't exist, CFWeaver creates them.

`OutputFormat`

Optional. The format to output: `html`, `md` or `json`. If unspecified, defaults to `html`.

`--check`

Optional. Only validates the model, and writes no output even if an output path is given. If the model is valid, CFWeaver prints a summary such as `Model is valid: 2 operations, 9 scenarios.`; otherwise it prints the errors. Warnings and exit codes are the same as for a normal run.

### Examples

```
cfweaver input.md -o C:/CFWeaverOutput/output.html

cfweaver C:/CFWeaver/myApi.md -o output.md -f md

cfweaver myApi.md -o - -f json

cfweaver myApi.md --check
```

### Output, Errors and Exit Codes

Progress messages are written to standard output. When the output is written to standard output with `-o -`, the progress messages are left out, so standard output contains only the result.

Errors and warnings are written to standard error. The model's errors are described in [Parser Errors](https://github.com/IanWold/CFWeaver/wiki/Parser-Errors); error `2` means the input file doesn't exist, and error `3` means no output path was given.

CFWeaver exits with code `0` when it writes the output, or when `--check` finds the model valid, even if there are warnings. It exits with code `1` when the input file doesn't exist, no output path was given, or the model has errors, and in that case it writes no output.

## Help and Version

```
cfweaver [-h|--help]

cfweaver --version
```

`--help`, or running `cfweaver` with no arguments, lists the arguments and options and then prints a short guide to the model syntax with a worked example.