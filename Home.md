# Dictionary

[In the Dictionary Page](https://github.com/Onheiron/promise-mix/wiki/Dictionary) you can find the complete dictionary of alphabetically ordered methods with a short description.
Stay tuned for future details.

# Basic Mix

Basic Mix methods are available since `v1.0` and extend `Promise` functionalities for a cleaner composition:

* [Aggregate](https://github.com/Onheiron/promise-mix/wiki/Aggregate) **(Deprecated since 1.8)**: this method simply aggregates the results of various `Promise`s into an `Object`. This way you can directly label each result and pass the aggregate downstream or return it to a remote caller as-is.
* [Combine](https://github.com/Onheiron/promise-mix/wiki/Combine): this method behaves much like `aggregate`, but items are functions returning promises (or functions with callback pattern) which will receive as input the results of the previous items. This way you can build a context-aware object manipulating items obtained in earlier steps.
* [Merge](https://github.com/Onheiron/promise-mix/wiki/Merge): this method is just like regular `Promise.all` but array results will be flattened into a single main array. This way, if you have a sequence of `Promise`s to execute, you can merge all their results in a single array without having to flatten the results yourself.
* [Reduce](https://github.com/Onheiron/promise-mix/wiki/Merge): this method takes an input value and a list of functions returning promises (or functions with callback pattern) and calls each function with the result of the execution of the previous one, finally emits the last value as an output. This is useful if you need to elaborate an input through a series of subsequent functions using Promises.

# Mux / DeMux
Since `v1.3` the module features `mux` and `deMux` functionalities which let you use all the mix functions simultaneously on a series of `Promise`s originated from a input collection.
See [this wiki page](https://github.com/Onheiron/promise-mix/wiki/Mux-DeMux) for more details on Mux/DeMux.