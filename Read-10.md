# The Call Stack
A call stack is a mechanism for an interpreter to keep track of its place in a script that calls multiple functions. When a function is being called, the interpreter adds it to the call stack and starts carrying out the function until the current function is finished, the interpreter takes it off the stack.

An analogy for this is there is a worker (the script interpreter), when there is a task (function) assigned, the worker put the task on his work station (call stack) and start working on the task. Once the task is finished (function is finished), the worker takes the task off of his work station (the script interpreter takes the function off the call stack).

# Understanding the JavaScript call stack
What is the call stack and why it is needed? Understand call stack helps you know _how function hierarchy and execution order works_ in the JavaScript engine. The call stack is used for function invocation. In JavaScript, codes are read and run from top to bottom one by one because JavaScript engine is a _single-threaded interpreter comprising a single call stack_. That means, the call stack is **synchronous**.

When dealing with _asynchronous programming_ (ex. getting data from other sources such as database and through APIS), we use callback function, and event loop, and task queue to make sure we are still running JavaScript codes synchronously.

A call stack is a data structure that uses the Last In, First Out (LIFO) principle to **temporarily store** and manage function invocation. When a function is invoked, the parameters, variables, and the function are temporarily stored in the call stack. This is the reason why whenever possible, we should make local variables instead of global variables, so we can save spaces on temporary memory storage. When the function is finished, the memory related to the function is cleared.

A **stack overflow** means the browser (hosting environment) has reaches its maximum stack call it can accommodate. Once this happens, a stack error is thrown. This can occurs when there is a recursive function without an exit point (infinite loop).


# JavaScript Error Messages and Debugging
An error message is comprised with 1) a note if the error was properly handled, 2) type of error, 3) call stack.

### Type of Errors
**Reference Errors -**
This usually means you have variables being called but they are not defined. 

Fix: declare variables before any declaration is made on the variables.

**Syntax Errors -**
This means you write some codes but the codes are not written in how they should be written. This is like fixing grammar for programming language.

Fix: check the syntax of your codes. Some methods can only take in certain data types or if you are missing any symbols.

**Range Errors -**
This means you are doing something to make an element going outside of its normal range. For example, the length of an empty array is 0. If you try to make the array length shorter by deducting a number from an empty array, the length of the empty array cannot be -2 because it is out of its length range.

Fix: check your codes and see if you are doing something that makes an element go outside of its normal range.

**Type Errors-**
There are several data types in JavaScript. When you try to use or access certain data types that are incompatible, you will get this error message.

Fix: Make sure the data you try to use or access is defined or created already. Also check if the methods or statements you are using accept the data type you try to put in.

### Debugging
Use console.log() to check your codes in browsers or in a terminal. When there is an error, read the error message to see where does the error occurs and what type of error it is. Test your codes piece by piece to narrow down the problem.

### Call Stack
In an error message, the call stack shows the breaking point you set or where you have an error occurs. Setting breakpoints in you code helps you know which part of your codes work and which part do not. You can set breakpoints to help you narrow down your codes to where the error occurs.

### Handling Errors
When there is an error in your codes, that means anything comes after the error will not be executed. It will stop at where your error occurs. To avoid this, one of the ways is to use try and catch methods to fallback to a default state when an error occurs. This allows your codes to be executed down the line without being stopped by an error.

### Tools to Avoid Runtime Errors
Since JavaScript is not a compiled language that means you have to run your codes in order to see what is wrong with you codes. Good news is that there are some tools you can use to help you detect errors in your codes without having to run it every time such as quokka, eslint, and TypeScript.