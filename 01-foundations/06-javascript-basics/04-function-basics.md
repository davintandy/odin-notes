# Function Basics

## Introduction to Functions

A **function** is a reusable block of code designed to perform a particular task.

Functions allow us to:

- Reuse code without writing it repeatedly.
- Break complex problems into smaller, manageable tasks.
- Organize code into logical sections.
- Make programs easier to maintain, debug, and understand.

For example, instead of writing the same message multiple times:

```jsx
console.log("Hello!");
console.log("Hello!");
console.log("Hello!");
```

We can create a function and call it whenever needed:

```jsx
function sayHello() {
	console.log("Hello!");
}

sayHello();
sayHello();
sayHello();
```

The function contains the instructions, while calling the function executes them.

### Built-in vs. Custom Functions

JavaScript provides many built-in functions and methods that we can use without implementing them ourselves.

```jsx
console.log("Hello!");
Math.random();
alert("Welcome!");
```

We can also create our own functions to perform specific tasks.

```jsx
function greet() {
	console.log("Welcome to JavaScript!");
}

greet();
```

**Note**: A function that belongs to an object is called a method. For example, `console.log()` is a method of the `console` object.

## Function Declarations

A **function declaration** is one of the most common ways to define a function in JavaScript.

### Syntax

```jsx
function functionName(parameter1, parameter2) {
	// Function body
}
```

The structure consists of:

| **Component** | **Description** |
| --- | --- |
| `function` | Keyword used to declare a function |
| `functionName` | The name used to identify and call the function |
| `()` | Contains the function’s parameters |
| `{}` | Contains the instructions executed when the function is called |

### Example

```jsx
function greet() {
	console.log("Hello, World!");
}
```

Defining a function does not automatically execute its code. We must **call** or **invoke** it.

```jsx
greet();
```

We call a function by writing its name followed by parentheses `()`.

A function can also be called multiple times:

```jsx
function sayHello() {
	console.log("Hello!");
}

sayHello(); // Hello!
sayHello(); // Hello!
```

### Function Declaring Hoisting

Function declarations are hoisted, meaning JavaScript makes their declarations available before their actual position in the source code.

This allows us to call a declared function before its definition:

```jsx
sayHello();

function sayHello() {
	console.log("Hello!");
}
```

This works because JavaScript processes function declarations before executing the code.

However, this behavior does not apply in the same way to function expressions.

## Parameters and Arguments

Functions become more flexible when we allow them to receive input.

**Parameters** and **arguments** are closely related but have different meanings.

- **Parameters**: Variables listed inside the parentheses when defining a function.
- **Arguments**: Actual values passed to a function when calling it.

### Example

```jsx
function favoriteAnimal(animal) {
	console.log(animal + " is my favorite animal!");
}

favoriteAnimal("Goat");
```

In this example:

- `animal` is the parameter.
- `"Goat"` is the argument.

When the function is called, JavaScript assigns the argument value to the corresponding parameter.

The result is:

```
Goat is my favorite animal!
```

### Multiple Parameters and Arguments

A function can accept multiple parameters, separated by commas.

```jsx
function add(a, b) {
	return a + b;
}

add(5, 3); // Returns 8
```

Here:

| **Parameter** | **Argument** |
| --- | --- |
| `a` | `5` |
| `b` | `3` |

Arguments are assigned to parameters according to their position.

### Default Parameters

We can assign default values to parameters using the `=` operator.

A default value is used when the corresponding argument is omitted or explicitly passed as `undefined`.

```jsx
function greet(name = "Guest") {
	console.log(`Hello, ${name}!`);
}

greet("John"); // Hello, John!
greet(""); // Hello, Guest!
```

Default parameters make functions more flexible because callers do not always need to provide every argument.

### Missing and Extra Arguments

JavaScript does not automatically throw an error when the number of arguments differs from the number of parameters.

```jsx
function add(a, b) {
	return a + b;
}

add(5); // NaN
add(5, 3); // 8
add(5, 3, 2); // 8
```

In this example:

- Missing arguments become `undefined` if no default value is provided.
- Extra arguments are not automatically assigned to additional parameters.

## Return Values

A function can produce a result and send it back to the code that called it.

This result is called the **return value**.

We use the `return` keyword to return a value from a function.

### Example

```jsx
function add(a, b) {
	return a + b;
}

const result = add(5, 3);

console.log(result); // 8
```

What happens:

1. The `add()` function receives `5` and `3`.
2. JavaScript calculates `a + b`.
3. The `return` statement send the result back to the caller.
4. The returned value is assigned to `result`.

The function call is effectively replaced by its returned value.

### Return vs Console.log

One of the most important distinctions when learning functions is the difference between `return` and `console.log()`.

| **`return`** | **`console.log()`** |
| --- | --- |
| Sends a value back to the caller | Displays a value in the console |
| Allows the result to be stored in a variable | Does not provide the displayed value as the function’s return value |
| Can be used in further calculations | Primarily used for debugging and displaying information |

Example:

```jsx
function add(a, b) {
	console.log(a + b);
}

const result = add(5, 3);

console.log(result);
```

Output:

```
8
undefined
```

The first output is produced by `console.log()` inside the function.

The second output occurs because the function does not explicitly return a value.

Compare that with:

```jsx
function add(a, b) {
	return a + b;
}

const result = add(5, 3);

console.log(result); // 8
```

Use `return` when a function needs to produce a result that other parts of your program can use.

### Functions Without a Return Value

A function without a `return` statement automatically returns `undefined`.

An empty `return` also returns `undefined`.

```jsx
function sayHello() {
	console.log("Hello!");
}

const result = sayHello();

console.log(result); // undefined
```

### Return Immediately Ends Function Execution

Once JavaScript encounters a `return` statement, the function immediately stops executing.

```jsx
function checkAge(age) {
	if (age < 18) {
		return "Too young";
	}
	
	return "Access granted";
}

console.log(checkAge(16)); // Too young
console.log(checkAge(20)); // Access granted
```

Any code written after a `return` statement in the same execution path will not be executed.

```jsx
function example() {
	return 10;
	
	console.log("This will never run");
}
```

### Important: Avoid a Newline Immediately After `return`

JavaScript automatically inserts a semicolon after `return` when a newline follows it.

Incorrect:

```jsx
function add(a, b) {
	return
		a + b;
}

console.log(add(5, 3)); // undefined
```

Correct:

```jsx
function add(a, b) {
	return a + b;
}
```

Or use parentheses for a multiline expression:

```jsx
function add(a, b) {
	return (
		a + b
	);
}
```

## Function Scope

**Scope** determines where variables can be accessed in a program.

Variables declared inside a function belong to that function’s local scope.

### Local Variables

A variable declared inside a function cannot normally be accessed from outside that function.

```jsx
function greet() {
	let message = "Hello!";
	console.log(message);
}

greet(); // Hello!

console.log(message); // ReferenceError
```

The variable `message` only exists within the scope of `greet()`.

### Outer Variables

A function can access variables declared outside of itself.

```jsx
let userName = "John";

function greet() {
	console.log(`Hello, ${userName}!`);
}

greet(); // Hello, John!
```

JavaScript looks for a variable in the current scope first. If it cannot find it, it searches the surrounding outer scopes.

### Modifying Outer Variables

A function can also modify an outer variable when it is accessible.

```jsx
let userName = "John";

function changeName() {
	userName = "Alex";
}

changeName();

console.log(userName); // Alex
```

However, depending too heavily on shared outer variables can make code harder to understand and maintain.

### Variable Shadowing

When a local variable has the same name as an outer variable, the local variable takes precedence within its scope.

This is called **variable shadowing**.

```jsx
let userName = "John";

function greet() {
	let userName = "Alex";
	
	console.log(userName); // Alex
}

greet();

console.log(userName); // John
```

The local `userName` does not overwrite the outer variable. It simply shadows it inside the function.

### Global Variables

Variables declared outside all functions are generally available throughout their accessible scope.

These are commonly called global variables when declared in the global scope.

```jsx
const siteName = "My Website";

function showSiteName() {
	console.log(siteName);
}

showSiteName(); // My Website
```

**Best practice**: Minimize unnecessary global variables. Prefer local variables and function parameters because they make dependencies clearer and reduce unintended changes to shared data.

## Function Expressions

In JavaScript, functions are values. This means we can store them in variables, pass them to other functions, and use them like other values.

A **function expression** creates a function as part of an expression, commonly by assigning it to a variable.

### Syntax

```jsx
const functionName = function(parameters) {
	// Function body
};
```

### Example

```jsx
const greet = function() {
	console.log("Hello, World!");
};

greet();
```

Unlike a function declaration, this function does not need a name after the `function` keyword because it is stored in the variable `greet`.

An unnamed function is called an **anonymous function**.

### Function Declaration vs. Function Expression

| **Function Declaration** | **Function Expression** |
| --- | --- |
| Defined using `function name() {}` | Commonly assigned to a variable |
| Has a function name | Can be anonymous or named |
| Function declaration is hoisted | Function value is not available before its assignment executes |
| Can be called before its definition | Should be used after the assignment |

Example:

```jsx
// Function declaratoin
sayHello();

function sayHello() {
	console.log("Hello!");
}
```

```jsx
// Function expression
const sayHello = function() {
	console.log("Hello!");
};

sayHello();
```

### Functions as Values

Because functions are values, we can assign an existing function to another variable.

```jsx
function sayHello() {
	console.log("Hello!");
}

const greet = sayHello;

greet(); // Hello!
sayHello(); // Hello!
```

Notice the difference:

```jsx
const greet = sayHello; // Assigns the function itself
const result = sayHello(); // Executes the function and stores its return value
```

Without parentheses, we refer to the function itself. With parentheses, we invoke it.

### Callback Functions

A function can also be passed as an argument to another function.

A function passed into another function for later execution is called a **callback functoin**.

```jsx
function ask(question, yes, no) {
	if (confirm(question)) {
		yes();
	} else {
		no();
	}
}

function showAccepted() {
	console.log("You agreed!");
}

function showRejected() {
	console.log("You declined!");
}

ask("Do you agree?", showAccepted, showRejected);
```

Here:

- `ask()` receives three arguments.
- `showAccepted` and `showRejected` are passed as functions, not executed immediately.
- The appropriate callback is executed depending on the user’s response.

Callbacks are commonly used in JavaScript, especially with event listeners.

## Arrow Functions

**Arrow functions** provide a shorter syntax for writing function expressions.

They use the `=>` symbol, which is called the arrow syntax.

### Basic Syntax

```jsx
const functionName = (parameters) => {
	// Function body
};
```

Example using a regular function expression:

```jsx
const add = function(a, b) {
	return a + b;
};
```

Equivalent arrow function:

```jsx
const add = (a, b) => {
	return a + b;
};
```

### Implicit Return

When an arrow function contains only one expression, we can omit the curly braces `{}` and the `return` keyword.

The expression is automatically returned.

```jsx
const add = (a, b) => a + b;

console.log(add(5, 3)); // 8
```

This is called an **implicit return**.

### Arrow Functions With Different Numbers of Parameters

**One parameter**: Parentheses around the parameter can be omitted.

```jsx
const double = number => number * 2;

console.log(double(5)); // 10
```

However, keeping parentheses is also valid:

```jsx
const double = (number) => number * 2;
```

**No parameters**: Empty parentheses are required.

```jsx
const sayHello = () => "Hello!";

console.log(sayHello()); // Hello!
```

**Multiple parameters**: Parentheses are required.

```jsx
const multiply = (a, b) => a * b;

console.log(multiply(4, 5)); // 20
```

### Multiline Arrow Functions

When an arrow function contains multiple statements, we need curly braces.

However, curly braces also mean that we must explicitly use `return` if we want to return a value.

```jsx
const add = (a, b) => {
	const result = a + b;
	return result;
};

console.log(add(5, 3)); // 8
```

Without `return`, the function returns `undefined`.

### Arrow Functions vs. Regular Function Expressions

| **Regular Function Expression** | **Arrow Function** |
| --- | --- |
| `function(a) { return a * 2; }` | `a => a * 2` |
| Uses the `function` keyword | Uses `=>` |
| Requires explicit `return` to return a value | Can use implicit return for a single expression |
| Can be anonymous or named | Commonly used as an anonymous function expression |

Arrow functions are especially useful for short operations and callbacks.

Example with an event listener:

```jsx
button.addEventListener("click", () => {
	console.log("Button clicked!");
});
```

**Important**: Arrow functions are not completely interchangeable with regular functions. They do not have their own `this` value, which is an important distinction to learn when studying objects and more advanced JavaScript.

## JavaScript Call Stack

The **call stack** is a mechanism JavaScript uses to keep track of function calls and the order in which they are executed.

It follows the **Last In, First Out (LIFO)** principle.

This means the last function added to the stack is the first one to finish and be removed.

### How the Call Stack Works

Consider this example:

```jsx
function add(a, b) {
	return a + b;
}

function average(a, b) {
	return add(a, b) / 2;
}

const result = average(10, 20);

console.log(result); // 15
```

The execution follows these steps:

1. JavaScript starts executing the script and creates the global execution context.
2. `average(10, 20)` is called and added to the call stack.
3. Inside `average()`, JavaScript calls `add(10, 20)`.
4. `add()` is added on top of the stack.
5. `add()` calculates and return `30`, then is removed from the stack.
6. Execution returns to `average()`, which calculates `30 / 2` and returns `15`.
7. `average()` is removed from the stack.
8. JavaScript continues executing the remaining code.

### Visualizing the Call Stack

The stack changes as follows:

```
Initial execution:
-----------------
|    Global     |
-----------------

average() called:
-----------------
|   average()   |
-----------------
|    Global     |
-----------------

add() called:
-----------------
|     add()     |
-----------------
|   average()   |
-----------------
|    Global     |
-----------------

add() returns and is removed:
-----------------
|   average()   |
-----------------
|    Global     |
-----------------

average() returns and is removed:
-----------------
|    Global     |
-----------------
```

Each function call creates an execution context that keeps track of the function’s current execution state, including its local variables and where execution should resume afterward.

### Stack Overflow

The call stack has a limited capacity.

If too many function calls accumulate without completing, JavaScript can produce a **stack overflow error**.

A common cause is infinite recursion, where a function repeatedly calls itself without a proper stopping condition.

```jsx
function count() {
	count();
}

count(); // RangeError: Maximum call stack size exceeded
```

To avoid this, recursive functions need a condition that eventually stops further calls.

## Best Practices

Writing functions correctly is important, but writing function that are easy to understand and maintain is equally important.

### Use Descriptive Function Names

Function names should clearly describe what the function does.

Use action-oriented names, usually starting with a verb.

| **Prefix** | **Typical Purpose** | **Example** |
| --- | --- | --- |
| `show` | Display something | `showMessage()` |
| `get` | Retrieve a value | `getUserName()` |
| `calc` | Calculate something | `calcTotal()` |
| `create` | Create something | `createElement()` |
| `check` | Check a condition | `checkPermission()` |

Use `camelCase` for function names.

### Keep Functions Focused

A function should ideally perform one specific task.

Avoid combining unrelated operations into a single function.

Instead of:

```jsx
function processUser() {
	// Validate user
	// Calculate total
	// Display message
	// Update information
}
```

Consider separating responsibilities:

```jsx
function validateUser() {
	// Validate user
}

function calculateTotal() {
	// Calculate total
}

function displayMessage() {
	// Display message
}
```

Smaller functions are generally easier to test, debug, and reuse.

### Avoid Unnecessary Global Variables

Pass information into functions through parameters whenever possible.

This makes functions more independent and predictable.

```jsx
function calculateArea(width, height) {
	return width * height;
}

console.log(calculateArea(5, 4)); // 20
```

This is generally preferable to relying on global variables for the same information.