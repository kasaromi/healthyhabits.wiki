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