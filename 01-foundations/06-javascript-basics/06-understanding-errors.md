# Understanding Errors

## Introduction to Errors

Errors are a normal part of programming. Even experienced developers encounter errors while writing, testing, and maintaining code.

An **error** occurs when a program encounters a problem that prevents it from behaving as expected. Understanding errors is an essential programming skill because it allows developers to:

- Identify problems in their code.
- Understand why something is not working.
- Find the location instead of randomly changing code.
- Improve the reliability and quality of their programs.

### Why Are Error Messages Important?

When JavaScript encounters an error, it provides information that helps developers identify and investigate the problem.

For example:

```jsx
const a = "Hello";
const b = "World";

console.log(c);
```

This code produces an error because the variable `c` has not been declared.

The browser console displays something similar to:

```
Uncaught ReferenceError: c is not defiend
	at script.js:4:13
```

Although error messages might initially look confusing, they provide useful information about what went wrong and where to investigate.

**Key principle**: Do not treat an error messages as something to fear. Learn to read and understand them because they are one of the most useful tools for debugging programs.

## Anatomy of an Error Message

An error message contains several pieces of information that help developers investigate the problem.

Consider the following example:

```
Uncaught ReferenceError: c is not defiend
	at script.js:4:13
```

This message can be divided into several parts:

| **Component** | **Description** |
| --- | --- |
| `Uncaught` | Indicates that the error was not handled by an error-handling mechanism such as `try...catch` |
| `ReferenceError` | Identifies the type of error that occurred |
| `c is not defined` | Explains the specific problem |
| `script.js` | Identifies the file where the error originated |
| `4` | Identifies the line number |
| `13` | Identifies the character position (column number) |

Understanding these components helps narrow down the source of an error.

### Error Type and Message

The first part of an error message identifies the error type, while the following message explains what happened.

For example:

```
ReferenceError: username is not defined
```

- `ReferenceError` tells us the type of error.
- `username is not defined` tells us that JavaScript cannot find the variable `username` in the current scope.

Different error types indicate different kinds of problems, so identifying the type is a useful first step.

### File, Line, and Column Number

The error message usually includes a reference to the file and location where the error occurred.

For example:

```
script.js:10:5
```

This inidicates:

- File: `script.js`
- Line: `10`
- Column: `5`

Clicking the location in the browser console will often take you directly to the relevant code in the Developer Tools Sources panel.

**Important**: The highlighted line indicates where the error was detected or surfaced. The underlying cause might be somewhere else, such as an incorrect variable assignment or a function called earlier.

### Stack Trace

A **stack trace** shows the sequence of function calls that led to an error.

Consider this example:

```jsx
function add() {
	return c;
}

function print() {
	add();
}

print();
```

The error occurs because `c` has not been declared.

The sequence of execution is:

1. `print()` is called.
2. Inside `print()`, the function `add()` is called.
3. Inside `add()`, JavaScript attempts to access `c`.
4. JavaScript cannot find `c`, resulting in a `ReferenceError`.

The stack trace helps developers follow the sequence of function calls backward to understand how the program reached the error.

For example, a simplified stack trace might look like:

```
ReferenceError: c is not defiend
	at add (script.js:2:10)
	at print (script.js:6:3)
	at script.js:9:1
```

Reading from top to bottom:

- The error occurred inside `add()`.
- `add()` was called by `print()`.
- `print()` was called from the main script.

Stack traces are especially useful when errors occur inside multiple nested functions.

## Three Main Categories of Errors

JavaScript errors can generally be classified into three main categories:

1. Syntax errors.
2. Runtime errors.
3. Logic errors.

Understanding the differences makes it easier to determine how to investigate a problem.

| **Error Category** | **Description** | **Typical Behavior** |
| --- | --- | --- |
| Syntax Error | The code does not follow JavaScript’s grammatical rules | The affected code cannot be properly parsed or executed |
| Runtime Error | Something goes wrong while the program is executing | An operation fails during execution |
| Logic Error | The code runs, but the implementation does not produce the intended result | The program executes without necessarily displaying an error |

### Syntax Errors

A **SyntaxError** occurs when JavaScript encounters code that does not follow the language’s grammatical rules.

JavaScript cannot properly interpret the affected code.

Common causes include:

- Missing parentheses.
- Missing curly braces.
- Missing quotation marks.
- Incorrect punctuation.
- Incorrect use of JavaScript keywords.
- Unexpected tokens or characters.

Example:

```jsx
function sayHello() {
	console.log "Hello!";
}
```

The problem is the `console.log()` requires parentheses around its argument.

Correct version:

```jsx
function sayHello() {
	console.log("Hello!");
}
```

Another example:

```jsx
if (age > 18 {
	console.log("Access granted");
}
```

The closing parenthesis is missing.

Correct version:

```jsx
if (age > 18) {
	console.log("Access granted");
}
```

**How to recognize a SyntaxError**:

The error message may contain descriptions such as:

- `Unexpected token`
- `Unexpected identifier`
- `Missing ) after condition`
- `Unexpected end of input`

These messages indicate that JavaScript encountered something unexpected while interpreting the code.

### Runtime Errors

A **runtime error** occurs when the code has valid syntax but something goes wrong while it is being executed.

JavaScript can begin executing the program, but an operation fails when it is reached.

Common causes include:

- Calling something that is not a function.
- Accessing a property of `null` or `undefined`.
- Using an operation with an incompatible data type.
- Referencing a variable that is unavailable.
- Performing an operation that is not permitted.

Example:

```jsx
const name = "John";

name.push(" Doe");
```

The code is syntactically valid, but it fails during execution because `.push()` is not a String method.

This produces a `TypeError`.

Runtime errors can be represented by different JavaScript error types, including `ReferenceError` and `TypeError`.

### Logic Errors

A **logic error** occurs when the code executes successfully but produces an incorrect result because the implemented logic does not match the intended behavior.

Unlike syntax and runtime errors, logic errors do not necessarily generate an error message.

Example:

```jsx
const price = 100;
const quantity = 3;

const total = price + quantity;

console.log(total); // 103
```

The code runs without errors, but the calculation is incorrect.

The intended operation was multiplication, not addition.

Correct version:

```jsx
const price = 100;
const quantity = 3;

const total = price * quantity;

console.log(total); // 300
```

Other common causes include:

- Using the wrong mathematical operator.
- Incorrect conditional statements.
- Incorrect loop conditions.
- Using the wrong variable.
- Incorrect calculation order.
- Forgetting to account for special cases.

**Important**: Logic errors are often harder to identify because JavaScript may not provide an error message. Developers must compare the actual program behavior with the expected behavior.

## Common JavaScript Error Types

JavaScript provides several built-in error types. Three particularly important ones for beginners are:

- `ReferenceError`
- `SyntaxError`
- `TypeError`

These errors help identify the general nature of the problem.

### ReferenceError

A **ReferenceError** occurs when JavaScript attempts to access a variable that does not exist or has not yet been initialized in the current scope.

Common causes include:

- Referencing an undeclared variable.
- Misspelling a variable name.
- Accessing a variable outside its scope.
- Accessing a `let` or `const` variable before its initialization.

Example: Undeclared Variable

```jsx
const name = "John";

console.log(username);
```

Output:

```
ReferenceError: username is not defined
```

The problem is that `username` has never been declared.

Correct version:

```jsx
const name = "John";

console.log(name);
```

Example: Misspelled Variable

```jsx
const userName = "John";

console.log(username);
```

JavaScript is case-sensitive, so `userName` and `username` are different identifiers.

Correct version:

```jsx
const userName = "John";

console.log(userName);
```

Example: Variable Scope

```jsx
function greet() {
	const message = "Hello!";
}

console.log(message);
```

The variable `message` is declared inside the function and cannot be accessed from outside its scope.

Example: Accessing a Variable Before Initialization

```jsx
console.log(name);

const name = "John";
```

This produces a `ReferenceError` because `name` is accessed before its initialization.

**How to fix ReferenceErrors**:

1. Check whether the variable has been declared.
2. Check the spelling and capitalization of its name.
3. Check whether the variable is accessible in the current scope.
4. Check whether a `let` or `const` variable is being accessed before initialization.

### SyntaxError

A **SyntaxError** occurs when JavaScript encounters code that violates its grammatical rules.

It can occur when JavaScript parses a script or when dynamically evaluated code contains invalid syntax.

Common causes include:

- Missing or mismatched brackets.
- Missing parentheses.
- Incorrect punctuation.
- Unexpected tokens.
- Incorrectly structured expressions.

Example: Missing Parentheses

```jsx
console.log "Hello, World!";
```

Correct version:

```jsx
console.log("Hello, World!");
```

Example: Missing Curly Brace

```jsx
function greet() {
	console.log("Hello!");
```

Correct version:

```jsx
functoin greet() {
	console.log("Hello!");
}
```

Example: Incorrect Conditional Syntax

```jsx
if age > 18 {
	console.log("Adult");
}
```

Correct version:

```jsx
if (age > 18) {
	console.log("Adult");
}
```

**How to fix SyntaxErrors**:

1. Read the error message carefully.
2. Check the indicated line and surrounding lines.
3. Verify parentheses, curly braces, and square brackets.
4. Check quotation marks and punctuation.
5. Check whether keywords and expressions are written correctly.

Remember that a missing bracket can cause an error to be reported on a later line, so inspect the surrounding code rather than focusing exclusively on the indicated character.

### TypeError

A **TypeError** occurs when an operation cannot be performed, usually because a value has an incompatible data type or is being used in an inappropriate way.

A TypeError may occur when:

1. An operand or argument passed to an operation or function is incompatible with the expected type.
2. An attempt is made to modify a value that cannot be changed.
3. A value is used in an inappropriate way.

**Reason 1: Incompatible Data Types**

Different JavaScript data types support different operations and methods.

Example:

```jsx
const name = "John";

name.push(" Doe");
```

This produces an error similar to:

```
TypeError: name.push is not a function
```

The problem is that `.push()` is an Array method, not a String method.

Correct version:

```jsx
const name = "John";

const fullName = name.concat(" Doe");

console.log(fullName); // John Doe
```

**Reason 2: Modifying an Immutable Value**

Some JavaScript values cannot be modified directly.

For example, strings are immutable, meaning their individual characters cannot be changed.

```jsx
const name = "John";

name[0] = "K";

console.log(name); // John
```

The original string remains unchanged.

Strict mode can also produce a TypeError when an operation attempts to modify a read-only value.

**Reason 3: Using a Value Inappropriately**

A TypeError can also occur when attempting to perform an operation on a value that does not support it.

Example:

```jsx
const user = null;

console.log(user.name);
```

This produces an error similar to:

```
TypeError: Cannot read properties of null
```

The problem is that `null` does not contain a `name` property.

Correct version:

```jsx
const user = null;

if (user !== null) {
	console.log(user.name);
}
```

**How to fix TypeErrors**:

1. Check the data type of the value being used.
2. Confirm that the method or operation is supported by that data type.
3. Check whether a value is `null` or `undefined`.
4. Verify that the correct arguments are being passed to functions.
5. Make sure the operation is appropriate for the value.

## Errors vs. Warnings

Errors and warnings are both messages that help developers identify potential problems in their programs.

However, they have different meanings.

| **Errors** | **Warnings** |
| --- | --- |
| Indicate that something has gone wrong | Indicate a potential issue or something worth reviewing |
| An uncaught error can interrupt the current execution path | Usually do not stop program execution |
| Generally require investigation to restore the expected behavior | May provide suggestions for improving or preventing problems |
| Often displayed in red in the console | Often displayed in yellow in the console |

The colors are common conventions, not universal rules.

Example of an error:

```jsx
console.log(undefinedVariable);
```

This produces a `ReferenceError`.

Example of a warning:

```jsx
console.warn("This feature may be deprecated.");
```

The warning informs the developer about a potential issue but does not automatically stop the program.

**Important**: Warnings should not be ignored simply because they do not stop execution. They may indicate problems that could become more serious later.

## Debugging JavaScript

**Debugging** is the process of identifying, investigating, and fixing problems in a program.

There are several tools and techniques that help developers debug JavaScript.

### Read Error Messages

The first thing to do when encountering an error is to read the message carefully.

Identify:

- The error type.
- The specific error description.
- The file where the error occurred.
- The line and column number.
- The stack trace, if available.

Do not immediately change random lines of code.

First, understand what the error is telling you.

### Use `console.log()`

`console.log()` is one of the simplest and most commonly used debugging tools.

It allows developers to display variable values and check whether the program behaves as expected.

Example:

```jsx
let price = 100;
let quantity = 5;

const total = price * quantity;

console.log(price);
console.log(quantity);
console.log(total);
```

Output:

```
100
5
500
```

By displaying these values, we can check whether the calculations are correct.

We can also use `console.log()` to investigate conditional statements:

```jsx
const age = 20;

console.log(age);

if (age >= 18) {
	console.log("Adult");
} else {
	console.log("Minor");
}
```

This helps use understand which conditions are being evaluated and what values are being used.

### Other Useful Console Methods

JavaScript provides several console methods that are useful for debugging.

| **Method** | **Purpose** | **Example** |
| --- | --- | --- |
| `console.log()` | Displays general information and values | `console.log(userName)` |
| `console.error()` | Displays an error message | `console.error("Something went wrong")` |
| `console.warn()` | Displays a warning | `console.warn("Check this value")` |
| `console.table()` | Displays tabular data in a readable table | `console.table(users)` |
| `console.trace()` | Displays the current stack trace | `console.trace()` |
| `console.clear()` | Clears the console output | `console.clear()` |

Example using `console.table()`:

```jsx
const users = [
	{ name: "Alex", age: 25 },
	{ name: "John", age: 30 },
	{ name: "Sarah", age: 28 }
];

console.table(users);
```

This displays the array of objects in a structured table, making the information easier to inspect.

### Use Browser Developer Tools

Browser Developer Tools provide more advanced debugging capabilities.

The Console tab is particularly useful because it:

- Displays JavaScript errors and warnings.
- Allows developers to execute JavaScript commands.
- Displays values from `console.log()`.
- Provides links to the source of errors.

The Sources tab provides debugging functionality that allows developers to:

- Set breakpoints.
- Pause program execution.
- Execute code one step at a time.
- Inspect variable values.
- Follow the execution of functions.

These tools are especially useful when dealing with complex problems that are difficult to investigate using `console.log()` alone.

### Use Breakpoints

A **breakpoint** is a marker that tells the debugger to pause program execution at a specific line.

Once execution pauses, developers can inspect the program’s current state.

For example, consider:

```jsx
function calculateTotal(price, quantity) {
	const subtotal = price * quantity;
	const tax = subtotal * 0.1;
	const total = subtotal + tax;
	
	return total;
}

console.log(calculateTotal(100, 3));
```

A breakpoint can be placed inside `calculateTotal()` to inspect:

- The value of `price`.
- The value of `quantity`.
- The value of `subtotal`.
- The value of `tax`.
- The value of `total`.

Instead of displaying every variable using `console.log()`, the debugger allows us to examine values while the program is paused.

### Search for Error Messages

When you encounter an unfamiliar error, searching for its message can help you understand what caused it.

Useful resources include:

- MDN documentation.
- Stack Overflow.
- JavaScript tutorials.
- Developer forums.
- Official documentation for the relevant library or API.

A useful search strategy is to include the error type and message.

For example:

```
MDN ReferenceError variable is not defined
```

Or:

```
TypeError push is not a function JavaScript
```

When researching solutions:

1. Understand the explanation of the error.
2. Check whether the suggested solution applies to your situation.
3. Understand why the solution works.
4. Test the solution in your own code.

Avoid blindly copying solutions without understanding the underlying problem.

## A Practical Debugging Workflow

When something does not work, follow a systematic process instead of randomly changing code.

### Step 1: Reproduce the Problem

Try to make the error happen consistently.

Identify:

- What action triggers the problem?
- What input causes it?
- Does it happen every time?
- Which part of the program is affected?

### Step 2: Check the Console

Open the browser Developer Tools and inspect the Console tab.

Look for:

- Error messages.
- Warning messages.
- File references.
- Line numbers.
- Stack traces.

### Step 3: Identify the Error Type

Determine whether the problem is a:

- `SyntaxError`
- `ReferenceError`
- `TypeError`
- Logic error
- Another type of runtime error

Knowing the error type helps narrow down the possible causes.

### Step 4: Locate the Problem

Use the file name and line number to find the relevant code.

Inspect the surrounding code because the actual cause may be located earlier than the reported line.

### Step 5: Investigate Variable Values

Use `console.log()` or the debugger to inspect relevant variables.

Check whether:

- Variables contain the expected values.
- Data types are correct.
- Conditions evaluate correctly.
- Functions receive the correct arguments.
- Objects and DOM elements exist.

For example:

```jsx
const user = null;

console.log(user);
console.log(typeof user);
```

Checking the actual value can reveal why a particular operation fails.

### Step 6: Fix the Underlying Problem

Once the cause is understood, make the necessary changes.

Avoid adding unnecessary workarounds that hide the problem instead of fixing it.

### Step 7: Test Again

After making a change:

- Save the code.
- Refresh or rerun the program.
- Repeat the action that previously caused the error.
- Check whether the problem has been resolved.
- Verify that the change has not introduced another problem.

### Step 8: Remove Temporary Debugging Code

Once the problem is resolved, remove unnecessary debugging statements.

For example:

```jsx
console.log("Checking user...");
console.log(user);
console.log(user.age);
```

Temporary debugging statements should not remain in the final code unless they serve a useful purpose.

## `try...catch`: Handling Errors

JavaScript provides an error-handling mechanism called `try...catch`.

It allows developers to handle certain errors instead of allowing an uncaught exception to interrupt the current execution path.

### Basic Syntax

```jsx
try {
	// Code that might produce an error
} catch (error) {
	// Code executed when an error occurs
}
```

### Example

```jsx
try {
	console.log(userName);
} catch (error) {
	console.log("An error occurred!");
	console.log(error.message);
}
```

Because `userName` has not been declared, JavaScript produces a `ReferenceError`.

However, the `catch` block handles the exception.

Output:

```html
An error occurred!
userName is not defined
```

The program can continue execution after the `catch` block.

### Understanding the Error Object

The `catch` block receives an error object that contains information about the problem.

Common properties include:

| **Property** | **Description** |
| --- | --- |
| `error.name` | Identifies the type of error |
| `error.message` | Provides a description of the error |
| `error.stack` | Provides the stack trace when available |

Example:

```jsx
try {
	console.log(userName);
} catch (error) {
	console.log(error.name);
	console.log(error.message);
}
```

Output:

```
ReferenceError
userName is not defined
```

**Important**: `try...catch` does not automatically fix the underlying problem. It provides a way to handle an exception and respond appropriately.

It also does not catch every possible error. For example, ordinary syntax errors in a script prevent that script from being parsed, so they cannot be handled by a `try...catch` surrounding the invalid code.

For now, remember that `try...catch` exists as a fundamental JavaScript error-handling tool. More advanced applications will use it to handle expected failures and prevent unexpected application behavior.