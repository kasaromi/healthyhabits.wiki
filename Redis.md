### Redis structure

```javascript
users user1 [{
  habitName: swimming,
  previousDates: [{d100000: true}, {d100000: false},...]
  friendNo: '+44...',
  friendName: 'Rob',
  startDate: '10000'
}, ...
]
```

### Redis Functions

```javascript
addNewAction(client, username, action)
```

```javascript
getUserActions(client, username)
```

```javascript
completeDailyAction(client, username, status)
```