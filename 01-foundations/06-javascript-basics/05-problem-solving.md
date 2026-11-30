# Problem Solving

## Introduction to Problem Solving

**Problem solving** is the process of creating a solution that performs a specific task while satisfying all the requirements and constraints of a problem.

In programming, writing code is only one part of the process. The more important skill is understanding what needs to be accomplished and figuring out how to achieve it.

A programmer needs to:

- Understand the problem and its requirements.
- Identify the expected inputs and outputs.
- Develop a logical sequence of steps.
- Break complex problems into smaller tasks.
- Translate the solution into code.
- Test and improve the implementation.

### Why Is Problem Solving Important?

Beginners often focus heavily on learning programming syntax, but knowing how to write code does not automatically mean knowing how to solve problems.

For example, understanding how `if` statements and loops work is different from knowing how to combine them to solve a programming challenge.

Problem-solving skills allow develoeprs to:

- Approach unfamiliar problems systematically.
- Develop solutions without relying entirely on tutorials.
- Identify errors and improve existing solutions.
- Adapt their knowledge to different programming languages.
- Build more complex applications from smaller components.

**Key principle**: Programming is not just about telling a computer what to do. It is about figuring out what needs to be done and determining the correct steps to accomplish it.

## The Problem-Solving Process

A useful problem-solving framework consists of three main stages:

1. Understand the problem.
2. Plan the solution.
3. Break the problem down and solve it.

Following these stages helps prevent random trial and error and makes complicated problems easier to approach.

### Understanding the Problem

Before writing any code, make sure you understand exactly what the problem is asking.

If you misunderstand the requirements, you might spend time developing a solution that does not actually solve the problem.

To understand a problem:

- Read the instructions carefully.
- Rewrite the problem in simpler language.
- Identify the inputs required.
- Identify the expected outputs.
- Identify any restrictions or special conditions.
- Use examples, diagrams, or notes to clarify the logic.

A good way to check your understanding is to explain the problem to someone else using plain English.

If you cannot explain what needs to happen without referring to programming syntax, you may need to examine the problem further.

**Example:**

Problem:

> Write a program that takes two numbers and prints the larger number.
> 

Rewritten in plain English:

1. Get two numbers.
2. Compare the two numbers.
3. Determine which number is larger.
4. Display the larger number.

This makes the requirements much clearer before implementation.

### Plan the Solution

Once you understand the problem, determine how you will solve it.

Do not immediately start writing code. First, identify the steps necessary to transform the input into the expected output.

Consider the following questions:

| **Question** | **Purpose** |
| --- | --- |
| What is the input? | Identify the information the program receives |
| What is the expected output? | Determine what the program should produce |
| What operations are required? | Identify the calculations, comparisons, or transformations needed |
| What conditions must be checked? | Identify decisions that affect the program’s behavior |
| What steps are necessary? | Develop the algorithm that solves the problem |

For larger applications, additional questions may be necessary:

- Does the program require a user interface?
- What should the interface look like?
- What functionality should be available?
- Where will the program obtain its data?

The result of the planning stage should be an **algorithm** describing the solution from beginning to end.

### What Is an Algorithm?

An **algorithm** is a finite, ordered sequence of instructions used to solve a particular problem.

Think of an algorithm as a recipe:

- It receives the necessary information.
- It follows a sequence of steps.
- It performs the required operations.
- It produces the expected result.

An algorithm describes the logic of a solution rather than the syntax of a specific programming language.

For example, an algorithm for finding the larger of two numbers:

1. Receive two numbers.
2. Compare the first number with the second number.
3. If the first number is larger, select the first number.
4. Otherwise, select the second number.
5. Return the selected number.

The algorithm can then be translated into JavaScript, Python, or another programming language.

### Divide and Conquer

Complex problems can be difficult to solve all at once.

Instead of trying to implement the entire solution immediately, break it down into smaller and more manageable problems.

This technique is called **decomposition** or the **divide and conquer approach**.

The general process is:

1. Identify the major tasks required to solve the problem.
2. Divide them into smaller subproblems.
3. Choose the simplest subproblem to solve first.
4. Implement and test each subproblem individually.
5. Combine the completed subproblems into the final solution.

For example, imagine building a basic calculator.

Instead of implementing everything simultaneously, divide the project into smaller tasks:

| **Subproblem** | **Responsibility** |
| --- | --- |
| Get user input | Receive the numbers and selected operation |
| Addition | Calculate the sum of two numbers |
| Subtraction | Calculate the difference between two numbers |
| Multiplication | Calculate the product of two numbers |
| Division | Calculate the quotient of two numbers |
| Display result  | Show the calculated result |

Each task can be implemented and tested independently.

Once the individual components work correctly, they can be connected to create the complete calculator.

**Important**: You do not need to know every implementation detail before starting. Solving one subproblem can reveal additional steps or make other subproblems easier to understand.

## Pseudocode

**Pseudocode** is a way of describing the logic of a program using plain language instead of the exact syntax of a programming language.

It allows programmers to focus on the problem-solving process without worrying about syntax errors or language-specific rules.

Pseudocode acts as a bridge between an algorithm and its actual implementation.

### Why Use Pseudocode?

Pseudocode provides several benefits:

| **Benefit** | **Explanation** |
| --- | --- |
| Focus on logic | Allows you to think about the solution without worrying about programming syntax |
| Easier to understand | Can be understood by people who are familiar with basic programming concepts, regardless of their programming language |
| Simplifies implementation | Provides a clear sequence of instructions to translate into actual code |
| Identifies logical problems | Makes it easier to notice missing steps or incorrect conditions before implementation |
| Improves communication | Helps explain an algorithm to other developers or people from different technical backgrounds |
| Supports documentation | Can serve as an initial outline for documenting how a program works |

### Writing Pseudocode

Pseudocode does not have one universally required syntax. However, following some conventions makes it easier to read and understand.

Recommended guidelines:

1. Capitalize the initial word of important statements and control structures.
2. Write one instruction per line.
3. Use indentation to show hierarchy and nested operations.
4. Clearly indicate where multi-line structures end.
5. Avoid syntax specific to a particular programming language.
6. Use descriptive names related to the problem.
7. Keep instructions simple, concise, and readable.

### Common Pseudocode Constructs

The following constructs represent common programming operations:

| **Construct** | **Purpose** | **Example** |
| --- | --- | --- |
| `SEQUENCE` | Execute instructions in order | Receive input, calculate, display result |
| `IF` / `THEN` / `ELSE` | Make decisions based on conditions | Check whether a number is positive |
| `CASE` | Select an action from multiple alternatives | Choose an operation based on a menu selection |
| `FOR` | Repeat instructions a specified number of times | Loop through a list of numbers |
| `WHILE` | Repeat instructions while a condition is true | Continue until the user enters a valid value |
| `REPEAT` / `UNTIL` | Repeat instructions until a condition becomes true | Keep requesting input until it is valid |
| `CALL` | Execute another function or procedure | Call a function to calculate a total |

### Example: Finding the Larger Number

Problem: Receive two numbers and display the larger one.

Pseudocode:

```
INPUT first number
INPUT second number

IF first number is greater than second number
	DISPLAY first number
ELSE
	DISPLAY second number
END IF
```

JavaScript inplementation:

```jsx
function findLarger(a, b) {
	if (a > b) {
		return a;
	} else {
		return b;
	}
}

console.log(findLarger(10, 5)); // 10
```

The pseudocode describes the logic, while JavaScript provides the actual implementation.

## Solving a Problem Step by Step: FizzBuzz

FizzBuzz is a common beginner programming exercise that demonstrates how to apply problem-solving techniques using loops and conditional statements.

### Understand the Problem

The task is to write a program that:

1. Receives a number from the user.
2. Prints every number from `1` up to the entered number.
3. Prints “Fizz” instead of numbers divisible by `3`.
4. Prints “Buzz” instead of numbers divisible by `5`.
5. Prints “FizzBuzz” instead of numbers divisible by both `3` and `5`.

For example, if the input is `15`, the expected output is:

```
1
2
Fizz
4
Buzz
Fizz
7
8
Fizz
Buzz
11
Fizz
13
14
FizzBuzz
```

### Plan the Solution

Identify the required input, output, and operations.

| **Component** | **Description** |
| --- | --- |
| Input | A number entered by the user |
| Output | Numbers, `Fizz`, `Buzz`, or `FizzBuzz` |
| Repetition | A loop from `1` up to the entered number |
| Condition 1 | Check whether a number is divisible by both `3` and `5` |
| Condition 2 | Check whether a number is divisible by `3` |
| Condition 3 | Check whether a number is divisible by `5` |
| Default | Print the original number if `none` of the conditions match |

To determine whether a number is divisible by another number, we can use the modulus operator (`%`).

The modulus operator returns the remainder of a division.

```jsx
console.log(9 % 3); // 0
console.log(10 % 3); // 1
console.log(15 % 5); // 0
```

A remainder of `0` means that the number is divisible without a remainder.

### Write the Pseudocode

Translate the requirements into a sequence of instructions.

```
GET a number from the user

FOR each number from 1 to the entered number

	IF the current number is divisible by 3 AND 5
		DISPLAY "FizzBuzz"
	
	ELSE IF the current number is divisible by 5
		DISPLAY "Buzz"
	
	ELSE
		DISPLAY the current number

END FOR
```

Notice that the condition for divisibility by both `3` and `5` must be checked first.

Otherwise, a number such as `15` would match the divisibility-by-3 condition before JavaScript could check whether it is divisible by both numbers.

### Divide the Problem into Subproblems

Instead of implementing everything immediately, solve each component individually.

**Subproblem 1: Get user input**

```jsx
let answer = parseInt(
	prompt("Enter a number for FizzBuzz:")
);
```

This asks the user to enter a number and stores the result in answer.

`parseInt()` converts the input into an integer.

**Subproblem 2: Create a loop**

```jsx
for (let i = 1; i <= answer; i++) {
	console.log(i);
}
```

The loop:

- Start at `1`.
- Continues while `i` is less than or equal to `answer`.
- Increments `i` by `1` after each iteration.

**Subproblem 3: Check divisibility by `3`**

```jsx
for (let i = 1; i <= answer; i++) {
	if (i % 3 === 0) {
		console.log("Fizz");
	} else {
		console.log(i);
	}
}
```

**Subproblem 4: Check divisibility by `5`**

Add another condition:

```jsx
for (let i = 1; i <= answer; i++) {
	if (i % 3 === 0) {
		console.log("Fizz");
	} else if (i % 5 === 0) {
		console.log("Buzz");
	} else {
		console.log(i);
	}
}
```

**Subproblem 5: Check divisibility by both `3` and `5`**

Add the combined condition at the beginning:

```jsx
for (let i = 1; i <= ansewr; i++) {
	if (i % 3 === 0 && i % 5 === 0) {
		console.log("FizzBuzz");
	} else if (i % 3 === 0) {
		console.log("Fizz");
	} else if (i % 5 === 0) {
		console.log("Buzz");
	} else {
		console.log(i);
	}
}
```

### Combine the Solution

After verifying that each subproblem works, combine everything into the complete program.

```jsx
let answer = parseInt(
	prompt("Enter a number for FizzBuzz:")
);

if (Number.isNaN(answer) || answer < 1) {
	console.log("Please enter a positive number.");
} else {
	for (let i = 1; i <= answer; i++) {
		if (i % 3 === 0 && i % 5 === 0) {
			console.log("FizzBuzz");
		} else if (i % 3 === 0) {
			console.log("Fizz");
		} else if (i % 5 === 0) {
			console.log("Buzz");
		} else {
			console.log(i);
		}
	}
}
```

The final program combines user input, loops, conditional statements, and the modulus operator to solve the original problem.

What FizzBuzz teaches:

- Understand the requirements before writing code.
- Identify the inputs and expected outputs.
- Translate requirements into an algorithm.
- Write pseudocode before implementation.
- Break the problem into smaller components.
- Implement and test each component individually.
- Pay attention to the order of conditional statements.

## What to Do When You Get Stuck

Getting stuck is a normal part of programming. Even experienced developers encounter problems they cannot solve immediately.

Instead of repeatedly trying random solutions, approach the situation systematically.

Three useful strategies are debugging, reassessing, and researching.

### Debug

**Debugging** is the process of identifying, investigating, and fixing errors in a program.

When something does not work as expected:

- Read the error message carefully.
- Identify where the problem occurs.
- Check the values stored in variables.
- Follow the program's execution step by step.
- Verify that each condition behaves as expected.
- Test individual components separately.

Example:

```jsx
let number = 10;

if (number % 3 = 0) {
	console.log("Fizz");
}
```

The condition contains an error because `=` is an assignment operator, not a comparison operator.

Correct version:

```jsx
let number = 10;

if (number % 3 === 0) {
	console.log("Fizz");
}
```

Understanding why an error occurs is more valuable than simply copying a corrected version.

### Reassess the Problem

Sometimes the issue is not an incorrect line of code but an incorrect understanding of the problem or its overall approach.

When this happens:

1. Step away from the current implementation.
2. Re-read the original requirements.
3. Examine the algorithm again.
4. Look for unnecessary complexity.
5. Consider a simpler approach.
6. Rewrite the solution if necessary.

An effective technique is to reduce the problem to a simpler version.

For example, suppose you are asked to find the third-largest number in a list of ten numbers.

Instead of solving the entire problem immediately, simplify it:

1. Find the larger of two numbers.
2. Find the largest number among three numbers.
3. Find the largest number in a list.
4. Expand the approach to identify the third-largest number.

Solving a simpler version helps establish the underlying logic before introducing additional complexity.

### Research

There is no need to reinvent every solution yourself.

Other developers may have already encountered and solved similar problems.

Useful research resources include:

- Official documentation.
- Programming tutorials.
- Developer forums.
- Stack Overflow.
- GitHub repositories.
- Technical articles.

However, avoid immediately searching for the complete solution to a programming challenge.

Instead:

- Research the specific concept you do not understand.
- Look for explanations of individual subproblems.
- Understand why an example works.
- Adapt the knowledge to your own implementation.

The goal is to learn how to solve the problem independently, not simply obtain a working solution.

## Improving Problem-Solving Skills

Problem solving is a skill that improves through consistent practice.

Understanding programming concepts is important, but applying those concepts to unfamiliar problems is what develops problem-solving ability.

### Practice Regularly

Try solving different types of problems, such as:

- Mathematical exercises.
- Logic puzzles.
- Number manipulation.
- String manipulation.
- Array operations.
- Conditional statements.
- Looping challenges.
- Small programming projects.

As you encounter more problems, you will gradually recognize patterns and become more comfortable selecting appropriate approaches.

### Focus on Understanding, Not Just Getting the Answer

When solving a programming challenge, do not stop once the code works.

Ask yourself:

- Why does this solution work?
- Can I explain each step?
- Are there simpler approaches?
- What happens with different inputs?
- What happens with unexpected inputs?
- Can I solve the same problem another way?

Understanding the reasoning behind a solution more valuable than memorizing the code.

### Learn from Other Solutions

After solving a problem independently, reviewing other developers’ implementations can help you discover:

- Different algorithms.
- More efficient approaches.
- Better ways to organize code.
- Useful programming techniques.
- Common mistakes and improvements.

Compare solutions to understand the reasoning behind their differences.

### Develop a Consistent Workflow

A practical routine for solving programming challenges:

1. Read the problem carefully.
2. Rewrite it in plain English.
3. Identify the inputs and expected outputs.
4. Create examples and consider edge cases.
5. Develop an algorithm.
6. Write pseudocode.
7. Break the problem into smaller tasks.
8. Implement one task at a time.
9. Test and debug the implementation.
10. Review the final solution and consider improvements.