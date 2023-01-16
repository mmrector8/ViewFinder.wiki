### `users` collection

```javascript
{
  username: {
    type: String,
    required: true,
    unique: true
  },
  email: {
    type: String,
    required: true,
    unique: true
  },
  password: {
    type: String,
    required: true
  },
  bio: {
    type: text,
    required: true
  },
  photos: [{
    type: ObjectId, 
    ref: "Photo"
  }]
}
```

### `spots` collection

```javascript
{
  latitude: {
    type: Number,
    required: true,
  },
  longitude: {
    type: Number,
    required: true,
  },
  name: {
    type: String,
    required: true
  },
  comments: [{
    type: ObjectId,
    ref: "Comment"
  }],
  photos: [{
    type: ObjectId, 
    ref: "Photo"
  }],
  condition: {
    type: String,
    required: true
  },
  transportation: {
    type: String,
    required: true
  },
  bestTimeOfDay: {
    type: String,
    required: true
  },
  payment: {
    type: String,
    required: true
  }
}
```

### `locations` collection


### `comments` collection


### `likes` collection


### `photos` collection

