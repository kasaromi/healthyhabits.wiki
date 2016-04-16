Check for a user in the database:

```javascript
url: '/checkUser'
method: 'post'
payload: {username: kasarovi}
response: [{
  actions: {
    name: swimming
    startDate: '100000000000' (miliseconds)
    datesAttempted: [{d10000000001: true}, {d1000...]
]
```

Add user to database:

```javascript
url: '/addUser'
method: 'post'
payload: {username: kasaromivi, password: password1}
response: 'user added'
```

Add a habit:

```javascript
url: '/addNewHabit'
method: 'post'
payload: {username: kasaromivi, habit: [habit info...]}
response: 'habit added'
```

Complete a habit for the day:

```javascript
url: '/completedHabit'
method: 'post'
payload: {username: kasaromivi, habit: habitName}
response: 'habit completed'
```