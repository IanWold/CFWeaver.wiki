The Control Flow State Model (CFSM) is defined as a Markdown file with specific syntax constraints. In theory, this makes the CFSM itself easy to render to facilitate collaboration by various stakeholders who may or may not be interested in the output from CFWeaver.

## Operations

At the highest level, the CFSM models one or more _operations_, where an _operation_ is considered to be a discrete unit of test. For example, if we are using CFWeaver to model a REST API for integration tests, each CFWeaver _operation_ would most likely correspond 1-to-1 with an endpoint in the API. CFWeaver can product tests for any of the traditional levels of testing (i.e. unit, integration, e2e, and so on) but was developed with integration tests primarily in mind.

The Markdown CFSM must contain at least one _operation_. Each _operation_ is an H1 header in markdown, and every _step_ must come after an _operation_ header.

```markdown
# Get all Items

* Step...
* Step...
* Step...

# Update an Item by ID

* Step...
* Step...
* Step...
```

## Steps

Each _operation_ contains one or more _steps_ in the form of a list bulleted with asterisks (`*`). _Steps_ correlate to the specific decision points within the logic of the operation, where the code might take different paths or return based on the result of some action. This is the most crucial part of the CFSM since _steps_ define the control flow of the code.

In the REST API example, I might have _steps_ being authentication, validation, and data access, since each of these actions might yield different results that change the flow of the code. As a general rule, a _step_ will almost always be an action followed by a condition that acts based on the result of the action; an "authentication" _step_ will have the action of checking whether the request is authorized followed by the condition that the endpoint will return if it is not authorized.

Each _step_ follows the form `<name>:<results>`, with `<name>` following the same rules as identifiers in most languages: it should contain only alphanumeric characters and not spaces or other special characters. Each _step_ in an _operation_ must have a different name.

```markdown
# Update Item by ID

* Authenticate: Results...
* Validate: Results...
* UpdateInDatabase: Results...
```

## Results

Recall that a _step_ is an action that has multiple results plus some conditional routing to different logic in the code. The CFWeaver _result_ is how we model those results-plus-conditions for each step. A _step_ should have at least two _results_, but CFWeaver doesn't strictly require more than one _result_ per action.

In our code, any _result_ might lead to one of a few different routings through the control flow:

* The _result_ might indicate that the _operation_ cannot proceed, so it returns without further processing,
* The _result_ might be considered "normal" or "successful" and allows the control flow to proceed to the next _step_ in the sequence, or
* The _result_ might indicate that some processing is unnecessary and branches the flow to some _step_ other than the next one in the sequence.

We can model each of these three scenarios in the CFSM. _Results_ are listed after the step name (following a semicolon), delimited with pipes (`|`) between them. So, a list of results could be: `Success | NotFound | Failure`, each _result_ name following the typical identifier rules (like _step_ names).

### Returning

By default, CFWeaver assumes that a _result_ is "normal" and would lead the control flow to proceed to the next _step_ in sequence. If we want to return out of the _operation_ we will need to specify that after the _result_ name. We do that with an equals sign (`=`) after the _result_ name.

```markdown
# Update Item by ID

* Authenticate: Success | Failure = 403
* Validate: Valid | NotValid = 400
* UpdateInDatabase: Updated = 200 | NotFound = 404 | Error = 500
```

What is being modeled above can be expanded to:

* Authentication can either succeed and proceed to validation, or fail and return 403
* Validation can either be valid and proceed to updating in database, or be invalid and return 400
* Updating the item in the database will return 200 if it succeeds, but if the item isn't found we return 404. Any other errors return 500. Because a _result_ without a return value proceeds to the next _step_, every _result_ on the last _step_ of an _operation_ must return a value.

### Branching

Branching can be modeled by specifying a subsequent step in the place of a return value for a particular result. The _step_ must be defined later in the same _operation_; CFWeaver doesn't support loops, so a _result_ can't branch back to an earlier _step_.

```markdown
# Upsert Item

* GetFromDatabase: Found = UpdateOnDatabase | NotFound = InsertOnDatabase | Error = 500
* UpdateOnDatabase: Completed = 200 | NotCompleted = 400 | Error = 500
* InsertOnDatabase: Completed = 200 | Error = 500
```

If no path through the _operation_ reaches a _step_, for example because every _result_ before it returns or branches past it, CFWeaver warns about it, since that's usually a mistake in the model.

### Conditions

A result can optionally specify the conditions that cause it to happen. While conditions aren't strictly required, they are vital to the utility of CFWeaver. When computing the possible control flow paths, CFWeaver keeps track of the conditions associated with each path. These conditions ultimately determine the nature of a test scenario for each path; the system under test will need to be made to meet these conditions for the test.

Conditions can be written out as sentences and follow a question mark (`?`) at the end of the result definition. Multiple conditions are chained together with "and" when the scenario table is generated.

```markdown
# Delete Item

* Authenticate: Success | Failure = 403 ? the client is not authenticated to delete
* Validate: Valid | NotValid = 400 ? the item id is less than 1
* DeleteFromDatabase: Deleted = 200 ? the item exists | NotFound = 200 ? the item does not exist | Error = 500 ? the database errors on DELETE
```

### Variables

Results can specify zero or more _variables_ to assign for the step, which appear in the output table in the same way the conditions do. Variables are defined in the same space as conditions, with a syntax that is similar to URL query strings.

After the `?`, a variable can be defined with `myVar = value`, where `myVar` is the name of the variable and `value` is its value. Multiple variables can be specified with `&`:

```markdown
# Create Item

* Authenticate: Success = 201 ? DidError = no | Failure = 403 ? the client is not authenticated to create & DidError = yes
```

Notice in the above example the variable `DidError` comes _after_ the condition specification. This order is not required. Furthermore, here we can say that conditions are a special kind of variable which don't require a name to be specified. The above is equivalent to the following:

```markdown
# Create Item

* Authenticate: Success = 201 ? DidError = no | Failure = 403 ? Condition = the client is not authenticated to create & DidError = yes
```

```markdown
# Create Item

* Authenticate: Success = 201 ? DidError = no | Failure = 403 ? DidError = yes & the client is not authenticated to create
```

If more than one _result_ along a path assigns the same variable, the output table shows the value from the latest one. Conditions are the exception: as described above, they are chained together with "and".

### Multi-Line Results

Writing results all out on a single line is a great help for simple steps, but can easily get long and difficult to parse if multiple results or variables are used. To make it easier to write and read, results can be specified on lines below the step definition:

```markdown
# Create Item

* Authenticate
    - Success ? DidError = no
    - Failure = 403 ? the client is not authenticated to create & DidError = yes
* Validate
    - Valid
    - NotValid = 400 ? the item id is less than 1
* GetFromDatabase
    - Found = UpdateOnDatabase
    - NotFound = InsertOnDatabase
    - Error = 500 ? DidError = yes
* UpdateOnDatabase
    - Completed = 200
    - Error = 500 ? DidError = yes
* InsertOnDatabase
    - Completed = 200
    - Error = 500 ? DidError = yes
```

In this example, specifying the results using `-` as the list bullet is equivalent to enumerating the results with `|` on the same line as the step definition.

## Comments

CFWeaver's parser is incredibly unsophisticated, however this is to our advantage. Any lines which don't begin with `#`, `*` or `-` are ignored, and so are `-` lists that come before an _operation_'s first _step_. This allows any comments or related documentation to be specified _around_ the CFWeaver portion of the document. Use `-` rather than `*` for comment lists, and keep them before the first _step_: after a _step_, `-` lines are read as that _step_'s [multi-line results](https://github.com/IanWold/CFWeaver/wiki/Control-Flow-State-Model#multi-line-results).

```markdown
This file contains the control flow models for the Items operations.

# Get Item

This endpoint is located at `/items/{itemId}`.

- `itemId`: int > 0

* Authenticate: Success | Failure = 403
* Validate: Valid | NotValid = 400
* GetFromDatabase: Found = 200 | NotFound = 404 | Error = 500
```
````

## Home

````markdown
## Install

1. [Download](https://github.com/IanWold/CFWeaver/releases) CFWeaver for your platform
2. Extract the ZIP file to the location of your choice
3. Ensure the CFWeaver executable is visible to your terminal

## Learn

* [Syntax for control flow modeling](https://github.com/IanWold/CFWeaver/wiki/Control-Flow-State-Model)
    * [Parser errors](https://github.com/IanWold/CFWeaver/wiki/Parser-Errors)
* [CLI reference](https://github.com/IanWold/CFWeaver/wiki/CLI-Reference)

## Quick Start

Save the following as `example.md`:

```
# Get an Item

* Authenticate: Success | Failure = 403 ? I am not authenticated to access items
* Validate: Success | Failure = 400 ? the request is invalid
* GetFromDatabase: Found ? the item exists | Not found = 404 ? the item does not exist | Error = 500 ? The items table errors on select
* Authorize: Success = 200 | Failure = 401 ? I am not authorized to access the specific item
```

In your terminal, run `cfweaver example.md -o output.html`.

Run `cfweaver --help` for a summary of the options and the model syntax.