## State Data Structure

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

## Database Data Structure

```javascript

users: { myusername: { 
               password: mypassword,
               habits: ['myhabitsarray']
               }
        }
```