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
    ref: "User"
  }]
}
```

### `spots` collection


### `locations` collection


### `comments` collection


### `likes` collection


### `photos` collection

