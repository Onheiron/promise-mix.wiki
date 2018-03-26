# Basics
The `Promise.combine({...})` function accepts as argument a JSON Object whose fields are _functions returning promises_ and will pass down-stream values of previous `Promise`s as input to the next function:

```javascript
const { userName } = req.params;
Promise.combine({
    user: () => User.findOne({name: userName}),
    posts: ({user}) => Post.find({author: user.id})
}).then((combined) => {
    res.send(combined);
})
```

The example above would return the fallowing JSON to the caller:

```javascript
{
  user: {/*... user data ...*/}
  posts: [/*... list of user's posts ...*/]
}
```

## Promisify
There's also a `Promise.fCombine({...})` version which makes use of `util.promisify(/* function with callback */)` to handle _functions with `(err, val)` callbacks_ instead of functions returning `Promise`s:

```javascript
const { userName } = req.params;
Promise.fCombine({
    user: (init, done) => User.findOne({name: userName}, done),
    posts: ({user}, done) => Post.find({author: user.id}, done)
}).then((combined) => {
    res.send(combined);
})
```

With the same output as above.

# Nesting
You can also nest combinations to build more complex outputs like this:

```javascript
const { userName } = req.params;
Promise.combine({
    user: () => User.findOne({name: userName}),
    feeds: ({user}) => Promise.combine({
        posts: () => Post.find({author: user.id}),
        likes: ({posts}) => Like.find({post: { $in: posts }})
    })
}).then((combined) => {
    res.send(combined);
})
```

Which will return the fallowing JSON:

```javascript
{
  user: {/*... user data ...*/}
  feeds: {
      posts: [/*... list of user's posts ...*/],
      likes: [/*... list of likes to user's posts ...*/]
  }
}
```

# Initialising
You can also initialise your combination chain with some data you previously obtained somehow:

```javascript
const { userName } = req.params;
Promise.combine({
    user: ({name}) => User.findOne({name}),
    feeds: ({name, user}) => Promise.combine({
        posts: () => Post.find({author: user.id}),
        activities: ({posts}) => Activity.find({user: user.id})
    })
}, { name: userName }).then((combined) => {
    res.send(combined);
})
```

This would output:

```javascript
{
  name: /* the user name from req.params */
  user: {/*... user data ...*/}
  feeds: {
      posts: [/*... list of user's posts ...*/],
      activities: [/*... list of user's activities ...*/]
  }
}
```

## Non-Object Initialising & Dev Worning

If the value you pass as initial value is not an `Object` (e.g. an `Array`, a `string`, a `number`...), then you'll find that value in an `_init` field of the combined output:

```javascript
const { userName } = req.params;
Promise.combine({
    user: ({_init}) => User.findOne({name: _init}),
    feeds: ({user}) => Promise.combine({
        posts: () => Post.find({author: user.id}),
        activities: ({posts}) => Activity.find({user: user.id})
    })
}, userName).then((combined) => {
    res.send(combined);
})
```

Output:

```javascript
{
  _init: /* the user name from req.params */
  user: {/*... user data ...*/}
  feeds: {
      posts: [/*... list of user's posts ...*/],
      activities: [/*... list of user's activities ...*/]
  }
}
```

When this happens, the module will issue a Warning if in develop environment to warn the developer of this particular behaviour.

# Concatenation

There's also a `somePromise._combine()` method which can be called on a `Promise` instance to inject its downstream directly as the combination init:

```javascript
const { userName } = req.params;
Promise.resolve({ name: userName })
  ._combine({
    user: ({name}) => User.findOne({name}),
    feeds: ({user}) => Promise.combine({
        posts: () => Post.find({author: user.id}),
        activities: ({posts}) => Activity.find({user: user.id})
    })
  }).then((combined) => {
    res.send(combined);
  })
```

Will output:

```javascript
{
  name: /* the user name from req.params */
  user: {/*... user data ...*/}
  feeds: {
      posts: [/*... list of user's posts ...*/],
      activities: [/*... list of user's activities ...*/]
  }
}
```

As for regular initialisation, non-object down-streams will be put into an `_init` field of the output combine:

```javascript
const { userName } = req.params;
Promise.resolve(userName)
  ._combine({
    user: ({_init}) => User.findOne({name: _init}),
    feeds: ({user}) => Promise.combine({
        posts: () => Post.find({author: user.id}),
        activities: ({posts}) => Activity.find({user: user.id})
    })
  }).then((combined) => {
    res.send(combined);
  })
```

Output:

```javascript
{
  _init: /* the user name from req.params */
  user: {/*... user data ...*/}
  feeds: {
      posts: [/*... list of user's posts ...*/],
      activities: [/*... list of user's activities ...*/]
  }
}
```