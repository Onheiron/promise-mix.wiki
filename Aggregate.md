# Deprecated since 1.8
Version 1.8 introduces the concept of **Operation** which wraps any kind of value (fixed values, functions, promises and other operations). Thanks to this, you can now pass any **Operation** to basic promise-mix methods so the previous difference between `aggregate` and `combine` is now gone, so we suggest to always use [combine](https://github.com/Onheiron/promise-mix/wiki/Aggregate/_edit).

# Basics
The `Promise.aggregate({...})` function accepts as argument a JSON Object whose fields are `Promise`s:

```javascript
const { userId } = req.params;
Promise.aggregate({
    user: User.findById(userId),
    posts: Post.find({author: userId})
}).then((aggregate) => {
    res.send(aggregate);
})
```

The example above would return the fallowing JSON to the caller:

```javascript
{
  user: {/*... user data ...*/}
  posts: [/*... list of user's posts ...*/]
}
```

# Nesting
You can also nest aggregates to build more complex outputs like this:

```javascript
const { userId } = req.params;
Promise.aggregate({
    user: User.findById(userId),
    feeds: Promise.aggregate({
        posts: Post.find({author: userId}),
        activities: Activity.find({user: userId})
    })
}).then((aggregate) => {
    res.send(aggregate);
})
```

Which will return the fallowing JSON:

```javascript
{
  user: {/*... user data ...*/}
  feeds: {
      posts: [/*... list of user's posts ...*/],
      activities: [/*... list of user's activities ...*/]
  }
}
```

# Initialising
You can also initialise your aggregate output with some data you previously obtained somehow:

```javascript
const { userId } = req.params;
Promise.aggregate({
    user: User.findById(userId),
    feeds: Promise.aggregate({
        posts: Post.find({author: userId}),
        activities: Activity.find({user: userId})
    })
}, { user_id: userId }).then((aggregate) => {
    res.send(aggregate);
})
```

This would output:

```javascript
{
  user_id: /* the user id from req.params */
  user: {/*... user data ...*/}
  feeds: {
      posts: [/*... list of user's posts ...*/],
      activities: [/*... list of user's activities ...*/]
  }
}
```

## Non-Object Initialising & Dev Worning

If the value you pass as initial value is not an `Object` (e.g. an `Array`, a `string`, a `number`...), then you'll find that value in an `_init` field of the aggregate output:

```javascript
const { userId } = req.params;
Promise.aggregate({
    user: User.findById(userId),
    feeds: Promise.aggregate({
        posts: Post.find({author: userId}),
        activities: Activity.find({user: userId})
    })
}, userId).then((aggregate) => {
    res.send(aggregate);
})
```

Output:

```javascript
{
  _init: /* the user id from req.params */
  user: {/*... user data ...*/}
  feeds: {
      posts: [/*... list of user's posts ...*/],
      activities: [/*... list of user's activities ...*/]
  }
}
```

When this happens, the module will issue a Warning if in develop environment to warn the developer of this particular behaviour.

# Concatenation

There's also a `somePromise._aggregate()` method which can be called on a `Promise` instance to inject its downstream directly as the aggregation init:

```javascript
const { userId } = req.params;
Promise.resolve({ user_id: userId })
  ._aggregate({
    user: User.findById(userId),
    feeds: Promise.aggregate({
        posts: Post.find({author: userId}),
        activities: Activity.find({user: userId})
    })
  }).then((aggregate) => {
    res.send(aggregate);
  })
```

Will output:

```javascript
{
  user_id: /* the user id from req.params */
  user: {/*... user data ...*/}
  feeds: {
      posts: [/*... list of user's posts ...*/],
      activities: [/*... list of user's activities ...*/]
  }
}
```

As for regular initialisation, non-object down-streams will be put into an `_init` field of the output aggregate:

```javascript
const { userId } = req.params;
Promise.resolve(userId)
  ._aggregate({
    user: User.findById(userId),
    feeds: Promise.aggregate({
        posts: Post.find({author: userId}),
        activities: Activity.find({user: userId})
    })
  }).then((aggregate) => {
    res.send(aggregate);
  })
```

Output:

```javascript
{
  _init: /* the user id from req.params */
  user: {/*... user data ...*/}
  feeds: {
      posts: [/*... list of user's posts ...*/],
      activities: [/*... list of user's activities ...*/]
  }
}
```