# Basics
The `Promise.merge([...])` function accepts as argument an Array whose items are `Promise`s:

```javascript
const { userId } = req.params;
Promise.merge([
    Post.find({author: userId}),
    Activity.find({user: userId})
]).then((merged) => {
    res.send(merged);
})
```

The example above would return the fallowing JSON to the caller:

```javascript
[
  /*... all user's posts ...
  ... all user's activities ...*/
]
```

# Nesting
You can also nest merges to flatten deeper outputs like this:

```javascript
const { userId } = req.params;
Promise.merge([
    Promise.merge([
        Post.find({author: userId}),
        fetchRemotePosts(userId)
    ]),
    Promise.merge([
        Activity.find({user: userId}),
        fetchRemoteActivities(userId)
    ])
]).then((merged) => {
    res.send(merged);
})
```

Which will return the fallowing JSON:

```javascript
[
  /*... all user's local and remote posts ...
  ... all user's local and remoteactivities ...*/
]
```

# Initialising
You can also initialise your merged output with some data you previously obtained somehow:

```javascript
const { userId } = req.params;
Promise.merge([
    Promise.merge([
        Post.find({author: userId}),
        fetchRemotePosts(userId)
    ]),
    Promise.merge([
        Activity.find({user: userId}),
        fetchRemoteActivities(userId)
    ])
], [ { other_stuff: 'whatever' } ]).then((merged) => {
    res.send(merged);
})
```

This would output:

```javascript
[
  { other_stuff: 'whatever' },
  /*... all user's local and remote posts ...
  ... all user's local and remoteactivities ...*/
]
```

## Non-Array Initialising

If the value you pass as initial value is not an `Array` (e.g. an `Object`, a `string`, a `number`...), then the module will just insert it in an array:

```javascript
const { userId } = req.params;
Promise.merge([
    Promise.merge([
        Post.find({author: userId}),
        fetchRemotePosts(userId)
    ]),
    Promise.merge([
        Activity.find({user: userId}),
        fetchRemoteActivities(userId)
    ])
], { other_stuff: 'whatever' }).then((merged) => {
    res.send(merged);
})
```

Output:

```javascript
[
  { other_stuff: 'whatever' },
  /*... all user's local and remote posts ...
  ... all user's local and remoteactivities ...*/
]
```

# Concatenation

There's also a `somePromise._merge()` method which can be called on a `Promise` instance to inject its downstream directly as the merge init:

```javascript
const { userId } = req.params;
Promise.resolve([{ other_stuff: 'whatever' }])
  ._merge([
        Post.find({author: userId}),
        fetchRemotePosts(userId)
    ]),
    Promise.merge([
        Activity.find({user: userId}),
        fetchRemoteActivities(userId)
    ])
  }).then((merged) => {
    res.send(merged);
  })
```

Will output:

```javascript
[
  { other_stuff: 'whatever' },
  /*... all user's local and remote posts ...
  ... all user's local and remoteactivities ...*/
]
```

As for regular initialisation, non-array down-streams will be put into an array:

```javascript
const { userId } = req.params;
Promise.resolve({ other_stuff: 'whatever' })
  ._merge([
        Post.find({author: userId}),
        fetchRemotePosts(userId)
    ]),
    Promise.merge([
        Activity.find({user: userId}),
        fetchRemoteActivities(userId)
    ])
  }).then((merged) => {
    res.send(merged);
  })
```

Output:

```javascript
[
  { other_stuff: 'whatever' },
  /*... all user's local and remote posts ...
  ... all user's local and remoteactivities ...*/
]
```