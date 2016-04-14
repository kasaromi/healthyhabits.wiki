## State data structure

The state will be the following object:

###### When logged out:
```javascript
state = {}
```

###### When logged in:
```javascript
state =
{
  username: kasaromivi,
  habits: [
    {
      name: 'practice coding every day for one week',
      frequency: ['17/04/2016', '18/04/2016', '19/04/2016', '20/04/2016'],
      startDate: '14/04/2016',
      endDate: '20/04/2016',
      completedDates: ['14/04/2016', '15/04/2016']
      failedDates: ['16/04/2016']    
    },
    {
      ... another habit
    }, ... the list of habits
  ]
}
```

## Database
#### Data Structure

```javascript
Hash = users
key = username1
value = {
          password: password1,
          habits: [their habits array]
        }
```

#### Redis functions

###### When a new user signs up, check if their username is taken or not with:
```javascript
hgetall(users)
```

###### With an available username, store it with an empty habits array:
```javascript
hset(users, username1, "{password: password1, habits: []}")
```

###### When a user adds or modifies a habit, we will fetch the data corresponding to their username:
```javascript
hget(users, username1)
```