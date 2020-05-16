## 1.3 Introduction to variables
- *Data* is any sequence of symbols (numbers, letters, etc …) that can be interpreted to mean something.
- A *value* is a single piece of data stored in memory.
- A *variable* is a named region of memory.
- An *identifier* is the name that a variable is accessed by.
- A *type* tells the program how to interpret a value in memory.
- Instead of directly accessing memory to acquire data value, we use *‘object’*. *Value* is stored by *object* and compiler knows where in memory to look for that value (= we indirectly access value through object).
- Thus, objects typically refers to a variable, data structure in memory, or function. In C++, functions are excluded from the term object.
- Definition: int x;
- When program is run (=runtime), the variable will be *instantiated* (= object created and assigned a memory address). Variable must be *instantiated* before they can be used to store values. Instantiated object is also called **instance**.
- In C++, variable type must be known at compile-time and types cannot be changed without recompiling.
Best practice: better to define multiple variables in multiple lines rather than in a single statement for better readability!
- Best practice: better to define multiple variables in multiple lines rather than in a single statement for better readability!
## 1.4 Variable Assignment and Initialization
- Int width; // define an integer variable named width
- Width = 5; // copy assignment of value 5 into variable width
- Copy assignment copies the value on the right-hand side to the variable on the left-hand side.
- Initialization = definition + assignment
  - Int width = 5; //copy initialization of value 5 into variable width
  - Int width( 5 ); // direct initialization of value 5 into variable width
  - Int width{ 5 }; // direct brace initialization (preffered)
  - Int width{}; // zero initialization to value 0
  - Int width{4.5}; // error: not all double values fit into an int. Copy and direct initialization would drop fractional 
 part and result in initialization of value 4 into variable width. Only brace initialization is safe from this!
- For advanced types, direct initialization may perform better.
- Prefer uniform (=direct brace) initialization over other initialization forms, and prefer initialization over assignment!
- Best practice: initialize variables upon creation!

## 1.5 Intro to iostream: cout, cin, and endl
- Since std::endl moves cursor to the next line AND flush the output stream, \n usually performs better.
- << is insertion operator; >> is extraction operator

## 1.6 Uninitialized variables and undefined behaviour
- Uninitialized variable: unlike other languages, C/C++ doesn’t initialize most variabeles to a given value (such as zero) automatically. Thus, when a variable is assigned a memory location by the compiler but not initialized, the default value of that variable may be whatever garbage value happens to already be in that memory location!
- Always initialize your variables upon creation!

## 1.7 Keywords and Naming Identifiers
- both styles: my_function_name and myFunctionName are common! Former (intercapped) is easier to read.
- Avoid naming the identifiers starting with an underscore, as these names are typically reserved for OS, library, and/or compiler use.
- Avoid abbreviations when naming identifiers.

## 1.8 Intro to literals and operators
- literal (= literal constant): fixed value that has been inserted directly into the source code.
- operators examples: operator+, operator>>, new, delete, throw
- The number of operands that an operator takes as input is called operator's *arity*.
  - **Unary** operators act on one operand. ex) -5: operator- takes literal operand 5 and flip its sign
  - **Binary** operators act on 2 operands. ex) 2 + 3, std::cout << "hi"

## 1.9 Intro to expressions
- expression: a combination of literals, variables, operators, and explicit function calls that produce a *single* output value. This output value is **result** of the expression as a result of **evaluation** of **expression**.
- ex) statement: `int x{ 2 + 3 }`
  - in the form of: `type identifier { expression }`
- expressions do not end in a semicolon, and cannot be compiled by themselves. It's part of a statement.
- **expression statement** is a statement that consists of an expression followed by a semicolon. ex) `x = 5;`
- Values calculated in an expression are **discarded** at the end of the expression.
- Statements are used when we want the program to *perform an action*, and expressions are used when we want the program to *calculate a value*.
- a statement may or may not contain an expression (ex. `int x;` is just a variable definition!)
- ex) `std::cout << x` is **expression statement** because it evaluates to a value (of type ostream&). This allows us to chain multiple outputs (`std::cout << x << y`). This ostream& object is discarded if not used.

## 1.10 Developing your first program
- Best practice: New programmers often try to write an entire program all at once, and then get overwhelmed when it produces a lot of errors. A better strategy is to add one piece at a time, make sure it compiles, an test it. Then when you're sure it's working, move on to the next piece.