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
    type: String,
    required: true
  },
  profilePicUrl: {
    type: String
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
  }]
}
```

### `locations` collection

```javascript
{
  zipcode: {
    type: Number,
    required: true
  },
  cityName: {
    type: String,
    required: true
  },
  spots: [{
    type: ObjectId,
    ref: "Spot"
  }]
}
```

### `comments` collection

```javascript
{
  body: {
    type: String,
    required: true
  },
  userId: {
    type: ObjectId,
    ref: "User"
  },
  spotId: {
    type: ObjectId,
    ref: "Spot"
  }
}
```

### `likes` collection

```javascript
{
  photoId: {
    type: ObjectId,
    ref: "Photo"
  },
  likerId: {
    type: ObjectId,
    ref: "User"
  }
}
```

### `photos` collection

```javascript
{
  url: {
    type: String,
    required: true
  },
  spotId: {
    type: ObjectId,
    ref: "Spot"
  },
  userId: {
    type: ObjectId,
    ref: "User"
  },
  genre: {
    type: String,
    required: true
  },
  description: {
    type: String
  },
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
  likes: [{
    type: ObjectId,
    ref: "Like"
  }]
}
```
