## `1` Input contains no operation definitions

The input markdown file must contain one or more [operations](https://github.com/IanWold/CFWeaver/wiki/Control-Flow-State-Model#operations) defined as H1 headers:

```markdown
# Operation 1

Steps...
```

## `101` Operation contains no step definitions

The operation does not enumerate any [steps](https://github.com/IanWold/CFWeaver/wiki/Control-Flow-State-Model#steps) as a markdown list using asterisks (`*`).

```markdown
# Operation 1

* Step1: ...
```

## `102` Operation has no name

The operation must have a name.

Inavlid:

```markdown
#
```

Valid:

```markdown
# Operation
```

## `201` Step definitions must include a single `:` separating the step name from the step results

There must be a colon (`:`) separating the step name from its results.

Invalid:

```markdown
* Step Result
```

Valid:

```markdown
* Step: Result
```

## `202` Step has no name

The step must have a name to the left of the colon:

Invalid:

```markdown
* : Result
```

Valid:

```markdown
* Step: Result
```

## `203` Step names must not contain spaces

The step name cannot have spaces.

Invalid:

```markdown
* First Step: Result
```

Valid:

```markdown
* FirstStep: Result
```

## `301` Result has no name

Results must have names.

Invalid:

```markdown
* Step: Success | | Failure
```

Valid:

```markdown
* Step: Success | NotFound | Failure
```

## `302` No return or goto value given for result

If a result name is succeeded by an equal sign (`=`) it must be followed by a return value or a step name.

Invalid:

```markdown
* Step: Result =
```

Valid:

```markdown
* Step: Result = 200
```

## `303` Result must not contain variables with duplicate names

If a result defines variables, it can not define the same variable more than once.

Invalid:

```markdown
* Step: Result = 302 ? myVar = yes & myVar = no
```

Valid:

```markdown
* Step: Result = 302 ? myVar = yes & myOtherVar = no
```
