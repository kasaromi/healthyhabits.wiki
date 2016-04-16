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