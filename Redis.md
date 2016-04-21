### Redis structure

```javascript
hash - users 

{
	Sam :  [ { 	habit: ‘swimming’ ,
					sponsor: ‘rob’,
					sponsorNum: 65974439,
					startDate: Date.now( ),
					DaysCompleted: [ bool, bool, bool, bool, bool ] }, 
				
				{ 	habit: ‘running’ ,
					sponsor: ‘kat’,
					sponsorNum: 12345678,
					startDate: Date.now( ),
					DaysCompleted: [ bool, bool, bool, bool, bool ] 
				}, 
	
	Rob : [ { 	habit: ‘coding’ ,
					sponsor: ‘kat’,
					sponsorNum: 65974439,
					startDate: Date.now( ),
					DaysCompleted: [ bool, bool, bool, bool, bool ]
				 }, 
				
				{ 	habit: ‘jumping’ ,
					sponsor: ‘sam’,
					sponsorNum: 12345678,
					startDate: Date.now( ),
					DaysCompleted: [ bool, bool, bool, bool, bool ] }, 
				}

}, ...
]
```

daysCompleted will be empty at start and will push in bool value everyday we need to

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