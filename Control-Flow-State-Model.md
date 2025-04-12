The Control Flow State Model (CFSM) is defined as a Markdown file with specific syntax constraints. In theory, this makes the CFSM itself easy to render to facilitate collaboration by various stakeholders who may or may not be interested in the output from CFWeaver.

## Operations

The CFSM defines one or more _operations_, with each operation considered a discrete unit of test. CFWeaver can product tests for any of the traditional levels of testing (i.e. unit, integration, e2e, and so on) but was developed with integration tests primarily in mind.

The Markdown CFSM must contain at least one operation. Each operation is an H1 header.

```markdown
# Operation 1

* _Step..._
* _Step..._
* _Step..._

# Operation 2

* _Step..._
* _Step..._
* _Step..._
```

## Steps

Each _operation_ contains one or more _steps_ in the form of a list bulleted with asterisks (`*`). Each step follows the form `<name>:<results>`, with `<name>` following the same rules as identifiers in most languages: it should contain only alphanumeric characters and not spaces or other special characters.

```markdown
# Operation 1

* Authenticate: _Results..._
* Validate: _Results..._
* GetFromDatabase: _Results..._
```

## Results

Results are enumerated with a bar (`|`) between them. Each result is only required to have a name, which has the same identifier restriction as the names of steps do. Each result can optionally specify a _return_ value. If a return value is specified, the "flow" through the control flow is stopped (it is assumed the application returns at that point). If no return value is specified, the flow proceeds to the next step. It is ideal to ensure that all results of the last step in the control flow have return values specified, so as to ensure every possible path through the system has a return value.

```markdown
# Get Item

* Authenticate: Success | Failure = 403
* Validate: Valid | NotValid = 400
* GetFromDatabase: Found = 200 | NotFound = 404 | Error = 500
```

### Branching

Branching can be modeled by specifying a subsequent step in the place of a return value for a particular result.

```markdown
# Upsert Item

* GetFromDatabase: Found = UpdateOnDatabase | NotFound = InsertOnDatabase | Error = 500
* UpdateOnDatabase: Completed = 200 | NotCompleted = 400 | Error = 500
* InsertOnDatabase: Completed = 200 | Error = 500
```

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

* Authenticate: Success ? DidError = no | Failure = 403 ? the client is not authenticated to create & DidError = yes
```

Notice in the above example the variable `DidError` comes _after_ the condition specification. This order is not required. Furthermore, here we can say that conditions are a special kind of variable which don't require a name to be specified. The above is equivalent to the following:

```markdown
# Create Item

* Authenticate: Success ? DidError = no | Failure = 403 ? Condition = the client is not authenticated to create & DidError = yes
```

```markdown
# Create Item

* Authenticate: Success ? DidError = no | Failure = 403 ? DidError = yes & the client is not authenticated to create
```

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
* InsertOnDatabase
    - Completed = 200
    - Error = 500 ? DidError = yes
```

In this example, specifying the results using `-` as the list bullet is equivalent to enumerating the results with `|` on the same line as the step definition.

## Comments

CFWeaver's parser is incredibly unsophisticated, however this is to our advantage. Any lines which don't begin with `#` or `*` are ignored. This allows any comments or related documentation to be specified _around_ the CFWeaver portion of the document; just note that you should use `-` for comment lists.

```markdown
This file contains the control flow models for the Items operations.

# Get Item

This endpoint is located at `/items/{itemId}`.

- `itemId`: int > 0

* Authenticate: Success | Failure = 403
* Validate: Valid | NotValid = 400
* GetFromDatabase: Found = 200 | NotFound = 404 | Error = 500
```