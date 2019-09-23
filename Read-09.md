# Promise API
There are 5 static methods of Promise class:

**Promise.all(promises)** – waits for all promises to resolve and returns an array of their results. If any of the given promises rejects, then it becomes the error of Promise.all, and all other results are ignored.

**Promise.allSettled(promises)** – waits for all promises to settle and returns their results as array of objects with:

* state: "fulfilled" or "rejected"

* value (if fulfilled) or reason (if rejected).

**Promise.race(promises)** – waits for the first promise to settle, and its result/error becomes the outcome. Any other results after the one settled are ignored.

**Promise.resolve(value)** – makes a resolved promise with the given value.

**Promise.reject(error)** – makes a rejected promise with the given error.

 


**Promise.all** means to run multiple promises to execute in parallel, and wait until all of them are ready. Several URLs are downloaded in parallel and the content will be processed when all the downloads are completed. Promise.all should be used with .catch().

Syntax: 

_let promise = Promise.all([…promises…]);_ // Takes in an array of promises

p.s. The order of the resulting array is the same as source promises. This means even some promises take longer time to completed, if they are earlier in order, they will be shown in the order as its source promises.

Where there's error or rejection in any of the promises inside Promise.all, Promise.all immediately rejects no matter if there are other successful promises that are already completed. Their results are ignored. Promise.all rejects as a whole if any promise rejects.

### Promise.allSettled

Promise.allSettled waits for all promises to settle.

_{status:"fulfilled", value:result}_ for successful responses,

_{status:"rejected", reason:error}_ for errors.

For each promise we get its status and value/error.

 

### Promise.race

Similar to Promise.all, but the result is the first settled promise no matter it returns a result or an error. The first promise here was fastest, so it became the result. After the first settled promise “wins the race”, all further results/errors are ignored.

Syntax:

_let promise = Promise.race(iterable);_

 

### Promise.resolve/reject

Promise.resolve(value) creates a resolved promise with the result value.

Syntax: 

_let promise = new Promise(resolve => resolve(value));_

The method is used for compatibility, when a function is expected to return a promise.

Use loadCached function to fetch URL and remembers (caches) its content. For future calls with the same URL it immediately gets the previous content from cache, but uses Promise.resolve to make a promise of it, so that the returned value is always a promise:

We can use _loadCached(url).then(…)_, because the function is guaranteed to return a promise. We can always use .then() after loadCached.

 

### Promise.reject

Promise.reject(error) creates a rejected promise with error.

Syntax:

_let promise = new Promise((resolve, reject) => reject(error));_

 

# Functional Programming
Functional programming is the process of building software by composing pure functions, avoiding shared state, mutable data, and side-effects.

Pure functions means it returns the same result if given the same arguments, and it does not cause any observable side effects. In other way of saying this is to write functions that only takes in value as parameters to the function. So we are just accessing parameters passed to the function. No external object. Pure functions are easier to test. p.s. Use const when defining functions.

Basically, if a function consistently yields the same result for the same input, it is referentially transparent. 

_Pure functions + immutable data = referential transparency_

 

# Refactoring
Refactoring codes are to clean up the codes and make them more easily to maintain and more efficient. Make sure to consider scaling the codes for future needs by writing functions that do one thing at a time and write the codes to be more efficient to use. Find any codes that are repetitive or are doing the same tasks, try to combine them together and make the codes shorter. Make the codes more clearly to read.