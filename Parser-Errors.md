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
* Step: Result = 200
```

## `202` Step has no name

The step must have a name to the left of the colon:

Invalid:

```markdown
* : Result
```

Valid:

```markdown
* Step: Result = 200
```

## `203` Step names must not contain spaces

The step name cannot have spaces.

Invalid:

```markdown
* First Step: Result
```

Valid:

```markdown
* FirstStep: Result = 200
```

## `204` Step names must be unique within an operation

Each step in an operation must have a different name. The same step name can be used in different operations.

Invalid:

```markdown
* Validate: Valid | NotValid = 400
* Validate: Valid = 200 | NotValid = 422
```

Valid:

```markdown
* ValidateRequest: Valid | NotValid = 400
* ValidateItem: Valid = 200 | NotValid = 422
```

## `205` Step has no results

A step must have at least one [result](https://github.com/IanWold/CFWeaver/wiki/Control-Flow-State-Model#results), either after the colon or as a `-` list below the step.

Invalid:

```markdown
* Authenticate
* Validate: Valid = 200 | NotValid = 400
```

Valid:

```markdown
* Authenticate
    - Success
    - Failure = 403
* Validate: Valid = 200 | NotValid = 400
```

## `206` Step must come after an operation heading

Every step must be listed under an [operation](https://github.com/IanWold/CFWeaver/wiki/Control-Flow-State-Model#operations) header. To write a list before the first operation, use `-` instead of `*`.

Invalid:

```markdown
* Note: this file models the Items API

# Get Item

* Authenticate: Success = 200 | Failure = 403
```

Valid:

```markdown
- Note: this file models the Items API

# Get Item

* Authenticate: Success = 200 | Failure = 403
```

## `301` Result has no name

Results must have names.

Invalid:

```markdown
* Step: Success | | Failure
```

Valid:

```markdown
* Step: Success = 200 | NotFound = 404 | Failure = 500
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

## `304` Result goes to a step that does not exist

When a result [branches](https://github.com/IanWold/CFWeaver/wiki/Control-Flow-State-Model#branching) to another step, that step must be defined in the same operation.

Invalid:

```markdown
* GetFromDatabase: Found = UpdateOnDatabase | NotFound = 404
* UpdateInDatabase: Completed = 200 | Error = 500
```

Valid:

```markdown
* GetFromDatabase: Found = UpdateInDatabase | NotFound = 404
* UpdateInDatabase: Completed = 200 | Error = 500
```

## `305` Result must go to a later step

A result can only [branch](https://github.com/IanWold/CFWeaver/wiki/Control-Flow-State-Model#branching) forward, to a step defined below it. CFWeaver doesn't support loops, so a result can't go back to an earlier step or to its own step.

Invalid:

```markdown
* Authenticate: Success | Failure = 403
* Validate: Valid = 200 | Retry = Authenticate
```

Valid:

```markdown
* Authenticate: Success | Failure = 403
* Validate: Valid = 200 | NotValid = 400
```

## `306` Result on the final step must have a return value

A result without a return value continues to the next step, so the results on the last step of an operation have nowhere to go. Each of them must [return](https://github.com/IanWold/CFWeaver/wiki/Control-Flow-State-Model#returning) a value.

Invalid:

```markdown
* Authenticate: Success | Failure = 403
* Validate: Valid | NotValid = 400
```

Valid:

```markdown
* Authenticate: Success | Failure = 403
* Validate: Valid = 200 | NotValid = 400
```

## `307` Return or goto value must be a number or a single step name; variables go after `?`

After a result's `=` comes either a number to [return](https://github.com/IanWold/CFWeaver/wiki/Control-Flow-State-Model#returning) or the name of a step to [branch](https://github.com/IanWold/CFWeaver/wiki/Control-Flow-State-Model#branching) to, and nothing else. [Variables](https://github.com/IanWold/CFWeaver/wiki/Control-Flow-State-Model#variables) and conditions go after a `?`.

Invalid:

```markdown
* Step: Success = 200 & Flag=yes
```

Valid:

```markdown
* Step: Success = 200 ? Flag=yes
```

## `308` Result has more than one condition; `&` separates variables, so it can't appear in a condition

Everything after a result's `?` is split at each `&`. Each part written `name=value`, where the name is a single word, is a [variable](https://github.com/IanWold/CFWeaver/wiki/Control-Flow-State-Model#variables), and any other part is the result's condition. A result can have only one condition, so a condition can't contain `&`.

Invalid:

```markdown
* Step: Failure = 400 ? sort & order are both missing | Success = 200
```

Valid:

```markdown
* Step: Failure = 400 ? sort and order are both missing | Success = 200
```

# Warnings

Warnings point out likely mistakes in a model that is otherwise well-formed. Their codes start at `1001`. CFWeaver writes them to standard error, or into its report with `--check -f json`, still writes its output, and exits with code `0`.

## `1001` No path reaches this step

No path through the operation reaches the step, so it never appears in a scenario. This usually means the results before it all return or branch past it.

```markdown
* First: Done = 200 | Skip = Third
* Second: Done = 201
* Third: Done = 202
```

Here `First` either returns `200` or branches to `Third`, so `Second` is never reached.