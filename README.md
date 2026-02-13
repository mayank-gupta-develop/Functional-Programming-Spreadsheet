📊 Functional Programming Spreadsheet

A lightweight spreadsheet engine built entirely with Vanilla JavaScript, powered by functional programming principles, recursive formula evaluation, and dynamic DOM generation.

This project simulates core spreadsheet behavior such as:
	•	Cell references (A1, B2, etc.)
	•	Range evaluation (A1:B5)
	•	Arithmetic parsing
	•	Built-in spreadsheet functions
	•	Recursive formula resolution

⸻

🚀 Live Demo

(Add your GitHub Pages link here after deployment)

⸻

🧠 Core Concepts Demonstrated

This project focuses on advanced JavaScript and computer science fundamentals:
	•	Functional programming patterns
	•	Higher-order functions
	•	Recursion
	•	Regex-based parsing
	•	Infix expression evaluation
	•	Dynamic DOM generation
	•	Immutable data transformations
	•	Call stack evaluation logic

⸻

🏗 Architecture Overview

1️⃣ Dynamic Grid Generation

The spreadsheet grid (A–J, 1–99) is generated programmatically using:
	•	charRange() for column labels
	•	range() for row numbers
	•	window.onload to build the DOM dynamically

No static HTML grid is written manually.

⸻

2️⃣ Formula Evaluation Engine

Formulas start with = and are evaluated using a multi-stage pipeline:
	1.	Remove whitespace
	2.	Expand cell ranges (A1:B5)
	3.	Replace cell references with values
	4.	Evaluate high-precedence operators (*, /)
	5.	Evaluate low-precedence operators (+, -)
	6.	Apply built-in spreadsheet functions
	7.	Recursively evaluate until stable

const evalFormula = (x, cells) => {
  ...
  return functionExpanded === x 
    ? functionExpanded 
    : evalFormula(functionExpanded, cells);
}

This recursive approach ensures complete expression resolution.

⸻

📚 Supported Spreadsheet Functions

Function	Description
sum()	Adds numbers
average()	Calculates mean
median()	Returns median value
even()	Filters even numbers
someeven()	Checks if any number is even
everyeven()	Checks if all numbers are even
firsttwo()	Returns first two elements
lasttwo()	Returns last two elements
has2()	Checks if array includes 2
increment()	Increments all numbers
random()	Generates random number in range
range()	Creates numeric range
nodupes()	Removes duplicates

Example:

=SUM(A1:A5)
=MEDIAN(1,2,3,4)
=RANGE(1,10)
=INCREMENT(2,4,6)


⸻

🧩 Expression Parsing

Arithmetic expressions are evaluated using:
	•	Regular expressions
	•	Infix-to-function mapping
	•	Operator precedence handling
	•	Recursive reduction

Example:

=2+3*4

Correctly evaluates multiplication before addition.

⸻

🧪 Edge Case Handling
	•	Prevents circular self-references
	•	Removes whitespace
	•	Case-insensitive function matching
	•	Graceful fallback for unknown functions

⸻

🛠 Tech Stack
	•	HTML5
	•	CSS3
	•	Vanilla JavaScript (ES6+)
	•	Functional Programming Concepts
	•	Regular Expressions
	•	Recursive Evaluation

No frameworks. No libraries.

⸻

📈 What This Project Demonstrates

This project showcases:
	•	Advanced array method mastery
	•	Recursive problem solving
	•	Functional abstraction
	•	Algorithmic thinking
	•	DOM manipulation at scale
	•	Regex-driven parsing engines

⸻

🎯 Future Improvements
	•	Circular dependency detection
	•	Error handling for invalid formulas
	•	Cell formatting support
	•	Export to CSV
	•	Dependency graph visualization
	•	Performance optimization for large sheets

⸻

👨‍💻 Author

Mayank Gupta
GitHub: https://github.com/mayank-gupta-develop

⸻

⭐ Why This Project Matters

This is not just a UI project.

It demonstrates:
	•	Expression parsing logic
	•	Functional programming discipline
	•	Spreadsheet engine fundamentals
	•	Algorithmic reasoning

A solid foundation for building interpreters, compilers, and data processing engines.
