## Endpoints
Check for a user in the database:

```javascript
url: '/checkUser'
payload: {username: kasaromivi}
```

Add user to databse:

```javascript
url: '/addUser'
payload: {username: kasaromivi, password: password1}
```

Add a habit:

```javascript
url: '/addNewHabit'
payload: {username: kasaromivi, habit: [habit info...]}
```

Complete a habit for the day:

```javascript
url: '/completedHabit'
payload: {username: kasaromivi, habit: habitName}
```