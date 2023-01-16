```javascript
{
  session: {
    user: {
      _id: '63c4514c0eee9e0068236414',
      username: 'anseladams',
      email: 'anseladams@gmail.com'
    }
  },

  errors: {
    photos: null,
    session: null
  },

  user: {
    _id: '63c4514c0eee9e0068236414',
    username: 'anseladams',
    email: 'anseladams@gmail.com',
    bio: 'Landscape photographer.'
  },

  locations: {
      '63c3adf85d6b6aeas5l252f6': {
        _id: '63c3adf85d6b6aeas5l252f6',
        zipcode: 95389,
        cityName: "Mariposa",
      },
      '63c3adf85d6b6aeas5l99921': {
        _id: '63c3adf85d6b6aeas5l99921',
        zipcode: 92328,
        cityName: "Lone Pine",
      },
      '63c3adf85d6b6aeas5l85af3': {
        _id: '63c3adf85d6b6aeas5l85af3',
        zipcode: 92252,
        cityName: "San Bernardino",
      }
  },

  spots: {
      '63c3adf85d6b6ae70f2e52f6': {
        _id: '63c3adf85d6b6ae70f2e52f6',
        latitude: 34.780956,
        longitude: -156.879634,
        name: "Glacier Point",
        condition: "Snowy",
        transportation: "Car",
        bestTimeOfDay: "Sunset",
        payment: "$$",
        comments: [
          {
            _id: '63c3adf85d6b6ae70f2e52f1',
            body: 'Golden Hour/Sunset is the best time to get good photos here!',
            userId: '65c3adt85d6b6ae80f2gg2f1',
            spotId: '63c3adf85d6b6ae70f2e52f6'
          },
          {
            _id: '63c3adf85d6b6ae70f2e52f2',
            body: 'Great location for shots of the Milky Way too!!',
            userId: '65c3adt85d6b6ae80fabc321',
            spotId: '63c3adf85d6b6ae70f2e52f6'
          },
          {
            _id: '63c3adf85d6b6ae70f2e52f3',
            body: 'Too crowded in the summer :(',
            userId: '65c3adt85d6b6ae80fdef654',
            spotId: '63c3adf85d6b6ae70f2e52f6'
          },
        ],
        __v: 0,
        createdAt: '2023-01-15T07:40:41.372Z',
        updatedAt: '2023-01-15T07:40:41.372Z'
      }
  },

  photos: {
      '63c3adf85d6b6ae70f939599': {
        _id: '63c3adf85d6b6ae70f939599',
        spotId: '63c3adf85d6b6ae70f2e52f6',
        userId: '65c3adt85d6b6ae80fdef654',
        username: "straightvibez",
        genre: "Landscape",
        likes: [{ photoId: '63c3adf85d6b6ae70f939599', likerId: '65c3adt85d6b6ae80f2gg2f1' }]
      },
      '63c3adf85d6b6ae70f939682': {
        _id: '63c3adf85d6b6ae70f939682',
        spotId: '63c3adf85d6b6ae70f2e52f6',
        userId: '65c3adt85d6b6ae80f2gg2f1',
        username: "anseladams",
        genre: "Landscape",
        likes: []
      },
      '63c3adf85d6b6ae70f939937': {
        _id: '63c3adf85d6b6ae70f939937',
        spotId: '63c3adf85d6b6ae70f2e52f6',
        userId: '65c3adt85d6b6ae80fabc321',
        username: "treelover",
        genre: "Astrophotography",
        likes: [
          { photoId: '63c3adf85d6b6ae70f939937', likerId: '65c3adt85d6b6ae80f2gg2f1' },
          { photoId: '63c3adf85d6b6ae70f939937', likerId: '65c3adt85d6b6ae80fdef654' },
        ]
      }
  }
}
```