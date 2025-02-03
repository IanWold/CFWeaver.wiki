## CFWeaver CLI

```
cfweaver [<InputFileName>]
    [-o|--output <OutputFileName>]
    [-f|--format <OutputFormat>]
```

### Arguments

`InputFileName`

_Required._ The relative or absolute path to the input file containing the control flow state diagram. This file must exist.

### Options

`OutputFileName`

_Required_. The relative or absolute path to the output file. If the directory or file doesn't exist, CFWeaver creates them.

`OutputFormat`

Optional. The file format to output; either `html` or `md`. If unspecified, defaults to `html`.

### Examples

```
cfweaver input.md -o C:/CFWeaverOutput/output.html

cfweaver C:/CFWeaver/myApi.md -o output.md -f md
```

### Notes

During the operation, logs and errors are output on the standard channel, whereas the compiled result (in HTML or Markdown) is only written to the specified output path.

## Help and Version

```
cfweaver [-h|--help]

cfweaver [--version]
```