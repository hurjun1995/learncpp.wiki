## 2.1 Intro to functions
- **function**: a reusable sequence of statements designed to do a particular job.
- function call: an expression that tells the CPU to interrupt the current function and execute another function.

## 2.2 Function return values
- Return by value: when the return statement is executed, the return value is copied from the function back to the caller.
- When the program is executed, the operating system makes a function call to *main*. *main* function's return value is status code.
- If you want to maximize portability, you should only use 0 or EXIT_SUCCESS to indicate a successful termination, or EXIT_FAILURE to indicate an unsuccessful termination.
- Always try to document what return value means!