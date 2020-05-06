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