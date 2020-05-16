## 2.1 Intro to functions
- **function**: a reusable sequence of statements designed to do a particular job.
- function call: an expression that tells the CPU to interrupt the current function and execute another function.

## 2.2 Function return values
- Return by value: when the return statement is executed, the return value is copied from the function back to the caller.
- When the program is executed, the operating system makes a function call to *main*. *main* function's return value is status code.
- If you want to maximize portability, you should only use 0 or EXIT_SUCCESS to indicate a successful termination, or EXIT_FAILURE to indicate an unsuccessful termination.
- Always try to document what return value means!

## 2.3 Intro to function parameters and arguments
- Function *parameter* is a variable used in a function. *Argument* is a value that's passed from caller to the function.
- **Pass by value**: When a function is called, all of the parameters of the function are created as variables, and the value of each of the arguments is **copied** into the matching parameter.
- Warning: `someFunction(a(), b()); // a() or b() may be called first`

## 2.4 Intro to local scope
- `int add(int x, int y) {...} // function parameters x and y are local variables`
- Local variables are destroyed in the opposite order of creation (stack!)
- Compiler may control creation/destroyer of an object for optimization.
- Best practice: define local variables as close to their first use as reasonable.

## 2.5 Why functions are useful, and how to use them effectively
- if a code snippet has a well-defined set of inputs and outputs, define a function for it even if the code is only done once!
- calculating a value and printing the calculated value should be in separate functions ("one task" rule!)

## 2.6 Whitespace and basic formatting
- Quoted text separated by nothing but whitespace (spaces, tabs, or newlines) will be concantenated:
  - `std::cout << "Hello "
     "world!"; // prints "Hello world!"`