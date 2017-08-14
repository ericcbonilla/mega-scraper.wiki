## Database Schema

### User 

id | email
--- | ---
int | string


### Task

id | keywords | last searched timestamp
--- | --- | ---
int | string | date

### Subscribers

id | taskId | userId
--- | --- | ---
int | int | int



## Workflow

### Subscribing to an event
User enters an email address and keywords.  Add the user to the user table (or see if existing) and add the keywords to the task table (or see if existing).  Add the user id and task id to the subscribers list


### Sending Notifications
Every x seconds, the web service reads from the task table.  It uses the reddit API to search for the links.  If found, it sends goes through the Subscribers table to send emails to each subscriber.  Rinse and repeat for all entries in the Tasks table.  


### Unsubscribing from Notifications
Should display a table to the user to list the Tasks they are subscribed to.  User clicks which task to unsubscribe from and we will update the subscribers table accordingly. IF an entry in the Task table does not have any subscribers, we delete that as well

