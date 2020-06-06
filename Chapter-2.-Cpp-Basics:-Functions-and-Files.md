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

## 2.7 Forward declarations and definitions
- A **forward declaration** allows us to tell the compiler about the existence of an identifier *before* actually defining the identifier.
- To write a forward declaration for a function, we use a declaration statement called a **function prototype**.
    - ex) int add(int x, int y);
- A **definition** actually implements (for functions or types) or instantiates (for variables) the identifier.
  - A definition is needed to satisfy the *linker*.
- A **declaration** is a statement that tells the *compiler* about the existence of an identifier and its type information.
- In C++, all definitions also serve as declarations. But the converse is not true!
- A declaration that isn't a definition is called **pure definition**.
- **one definition rule (ODR)**:
  - Within a given *file*, a function, object, type, or template can only have one definition.
  - Within a given *program*, an object or normal function can only have one definition
  - Types, templates, and inline functions and variables are allowed to have identical definitions in different files.
- ODR doesn't apply to pure declaration - you can have as many pure declarations for an identifier as you desire.
- int x; is definition, as it's both a definition and a declaration.

## 2.8 Programs with multiple code files
- To compile multi-file program, include all of the relevant code files on the compile line.
  - ex) g++ main.cpp add.cpp -o main // one output with multiple code files
- The compiler compiles each file individually. It doesn't know about the contents of other code files, or remember anything it has seen from previously compiled code files.
- `#include "add.cpp"` from main.cpp will cause the compiler to insert the contents of add.cpp directly into main.cpp instead of treating them as separate files.

## 2.9 Naming collisions and an introduction to namespaces
- **naming collision/conflict**: two identical identifiers are introduced into the same program in a way that the compiler or linker can't tell them apart.
- A **namespace** (namespace scope) is a region that allows you to declare names inside of it for the purpose of disambiguation. A name declared in a namespace won't be mistaken for an identical name declared in another scope!
- In C++, any name that is not defined inside a class, function, or a namespace is considered to be part of an implicitly defined namespace called the **global namespace or global scope**.
- When you use an identifier that is defined inside a namespace, you have to tell the compiler that the identifier lives inside the namespace.
  - Explicit namespace: **std::**cout
    - :: is called the **scope resolution operator**
  - `using namespace std;`: using directive
    - allows use to just use: `cout << "hello"`
- **best practice**: always use explicit namespace!



