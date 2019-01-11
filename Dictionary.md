Here is the current dictionary of all the included methods with a short description.
I hope this will get longer and longer, covering pretty much any letter.

## A

* **[aggregate](https://github.com/Onheiron/promise-mix/wiki/Aggregate) (Deprecated since 1.8):** Takes an object with promises for values and down-streams an object with the same keys as the input one, but with Promises results.
* **and:** Creates a promise that succeeds only if each given promise resolves with a value that verifies a given `check` function and down-streams a `Promise.all` of the checked Promises. If any Promise rejects no further Promise will be evaluated.
* **aside:** Executes some Promise in-between the down-stream, but discards its result and keeps down-streaming the original value. You can opt to even disregard any rejection of this aside Promise.

## C

* **check:** Forces a rejection if the down-stream doesn't match a given condition.
* **checkOrRevive:** Stops the downstream if it doesn't match a given condition and resolve with a new default value instead.
* **clean:** Removes any undefined, null or empty field or item in the down-stream.
* **[combine](https://github.com/Onheiron/promise-mix/wiki/Combine):** Like `aggregate`, but values are functions that return Promises and successive functions may access previous results as inputs.

## D

* **[deMux](https://github.com/Onheiron/promise-mix/wiki/Mux-DeMux):** Merges back muxed Promises executing a `Promise.all` with all the Promises in the original pool if an array was given as `mux` input, or a `Promise.aggregate` if an object was given as input.

## E

* **exists:** it works like `check`, but the check function is implicit and simply check the downstream is not undefined. So if the downstream is undefined it will reject with a given error.

## F

* **[fCombine](https://github.com/Onheiron/promise-mix/wiki/Combine):** Like `combine`, but accepts functions with callback pattern instead of functions returning promises.
* **[fReduce](https://github.com/Onheiron/promise-mix/wiki/Reduce):** Like `reduce`, but accepts functions with callback pattern instead of functions returning promises.
* **filter:** Filters out the down-streams of muxed Promises setting them to undefined.

## I

* **ifElse:** Checks the downstream on a given function then, if the check succeeds it executes a given `ifOperation`, otherwise it executes a given `elseOperation` passing the result downstream.

* **ignore:** Ignores any down-stream and resolves with an empty value.

## J

* **just:** Down-streams the value of the given key from the original down-stream object.

## L

* **log:** Logs the downstream with a given tag to the console.
* **loop:** Executes a given function iteratively until a given condition is met on the down-stream.

## M

* **map:** Converts items in a down-stream array or object into a series of muxed Promises, transforms them based on a given function and then merges back their down-streams into a single promise.
* **[merge](https://github.com/Onheiron/promise-mix/wiki/Merge):** Like `Promise.all`, but flattens the results of an array of Promises into a single array.
* **[mux](https://github.com/Onheiron/promise-mix/wiki/Mux-DeMux):** beaks an array or an object into a series of simultaneous Promise chains each one starting with one item as input. These simultaneous Promises may be chained independently using other chaining methods of this library, as well as the `then` method.

## O

* **or:** Accepts an array of functions returning Promises and executes them sequentially. If any one resolves then the whole `or` will immediately resolve without evaluating successive Promises.

## P

* **pick:** Accepts an array of keys and down-streams an object keeping only the given keys of the original down-stream

## R

* **[reduce](https://github.com/Onheiron/promise-mix/wiki/Reduce):** Like `combine`, but uses an array of functions returning promises instead of an object and passes the result of each one only to the next one.
* **revive:** Revives a rejected Promise, down-streaming the error or a default value if given.

## S

* **sleep:** Interrupts the down-stream for a given amount of milliseconds.

## W

* **when:** Executes a given function on the down-stream only if a given condition is met.

## X

* **xor:** Like `or`, but always evaluates all the Promises and rejects if more than one Promise resolves with non-empty values.