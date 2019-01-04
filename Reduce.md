# Basics
The `Promise.reduce([...])` function accepts as argument a JSON Array whose items are _functions returning promises_ and will pass down-stream the value of a `Promise` as input to the next function:

```javascript
const { userName } = req.params;
Promise.reduce([
    () => User.findOne({name: userName}),
    (user) => Post.find({author: user.id})
]).then((reduced) => {
    res.send(reduced);
})
```

The example above would return the fallowing JSON to the caller:

```javascript
[/*... list of user's posts ...*/]
```

## Promisify
There's also a `Promise.fReduce([...])` version which makes use of `util.promisify(/* function with callback */)` to handle _functions with `(err, val)` callbacks_ instead of functions returning `Promise`s:

```javascript
const { userName } = req.params;
Promise.fReduce([
    (init, done) => User.findOne({name: userName}, done),
    (user, done) => Post.find({author: user.id}, done)
]).then((reduced) => {
    res.send(reduced);
})
```

With the same output as above.

# Nesting
You can also nest reductions to build more complex outputs like this:

```javascript
const { userName } = req.params;
Promise.reduce([
    () => User.findOne({name: userName}),
    (user) => Promise.reduce([
        () => Post.find({author: user.id}),
        (posts) => Like.find({post: { $in: posts }})
    ])
]).then((reduced) => {
    res.send(reduced);
})
```

Which will return the fallowing JSON:

```javascript
[/*... list of likes to user's posts ...*/]
```

# Initialising
You can also initialise your reduction chain with some data you previously obtained somehow:

```javascript
const { userName } = req.params;
Promise.reduce([
    ({name}) => User.findOne({name}),
    (user) => Promise.reduce([
        () => Post.find({author: user.id}),
        (posts) => Like.find({post: { $in: posts }})
    ])
], { name: userName }).then((reduced) => {
    res.send(reduced);
})
```

This would output:

```javascript
[/*... list of user's activities ...*/]
```

# Concatenation

There's also a `somePromise._reduce()` method which can be called on a `Promise` instance to inject its downstream directly as the combination init:

```javascript
const { userName } = req.params;
Promise.resolve({ name: userName })
  ._reduce([
    ({name}) => User.findOne({name}),
    (user) => Promise.reduce([
        () => Post.find({author: user.id}),
        (posts) => Like.find({post: { $in: posts }})
    ])
  ]).then((reduced) => {
    res.send(reduced);
  })
```

Will output:

```javascript
[/*... list of user's activities ...*/]
```