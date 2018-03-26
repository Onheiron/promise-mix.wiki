# Basics
The `Promise.mux(...)` finction lets you start a stream of simultaneous `Promise`s which you can mix as if it were a single `Promise`:

```javascript
Promise.mux([1, 2, 3])
  .then((number) => {
    return Promise.resolve(number*2);
  })
  .deMux((numbers) => {
    res.send(numbers);
  });
```

The example above would return the fallowing JSON to the caller:

```javascript
[2, 4, 6]
```

You can also use a JSON `Object` as `mux` input:

```javascript
Promise.mux({ small: 1, medium: 10, big: 100 })
  .then((number) => {
    return Promise.resolve(number*2);
  })
  .deMux((numbers) => {
    res.send(numbers);
  });
```

The example above would return the fallowing JSON to the caller:

```javascript
{
  small: 2,
  medium: 20,
  big: 200
}
```

If the input was an `Array` and the down-stream before the `deMux` is an `Array` itself, then the results will be `deMux`-ed like a `Promise.all` call, thus the result will be an array of arrays:

```javascript
Promise.mux([1, 2, 3])
  .then((number) => {
    return Promise.resolve([number, number*5, number*10]);
  })
  .deMux((numbers) => {
    res.send(numbers);
  });
```

Output:

```
[[1, 5, 10], [2, 10, 20], [3, 15, 30]]
```

# Combination
Muxed `Promise`s handle all mix methods (`_aggregate`, `_combine`, `_fCombine`, `_merge`, `_reduce`, `_fReduce`):

```javascript
Promise.mux({ small: 1, medium: 10, big: 100 })
  ._combine({
    once: ({_init}) => Promise.resolve(_init),
    twice: ({once}) => Promise.resolve(once*2),
    trice: ({once}) => Promise.resolve(once*3)
  })
  .deMux((numbers) => {
    res.send(numbers);
  });
```

Output:


```javascript
{
  small: { once: 1, twice: 2, trice: 3 },
  medium: { once: 10, twice: 20, trice: 30 },
  big: { once: 100, twice: 200, trice: 300 }
}
```

# Concatenation

You can also use `somePromise._mux` to create a `Promise` mux on the go, thought the syntax is a little unusual:

```javascript
Promise.resolve({ small: 1, medium: 10, big: 100 })
  ._mux((mux) => {
    return mux._combine({
      once: ({_init}) => Promise.resolve(_init),
      twice: ({once}) => Promise.resolve(once*2),
      trice: ({once}) => Promise.resolve(once*3)
    })
    .deMux((numbers) => {
      return Promise.resolve(numbers);
    });
  }).then((numbers) => {
    res.send(numbers);
  });
```

Output:


```javascript
{
  small: { once: 1, twice: 2, trice: 3 },
  medium: { once: 10, twice: 20, trice: 30 },
  big: { once: 100, twice: 200, trice: 300 }
}
```