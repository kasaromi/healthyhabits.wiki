## State Data Structure

The state will be the following object:

```javascript
state =
{
  username: kasaromivi,
  habits: [
    {
      name: 'practice coding every day for one week',
      frequency: daily,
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