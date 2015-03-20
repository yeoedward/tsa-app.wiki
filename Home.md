#Welcome to the tsa-app wiki!

Here are the backend routes:

## Method: Post

```
/api/login
```
- username=**username**
- token=**token**

## Method: Post
```
/api/logout
```

## Method: Post
```
/api/checkin
```
- Requires session cookie.
- task_id=\<task_id\>

## Method: Get
```
/api/tasks
```
- Requires session cookie.
- Returns all possible tasks (with different statuses depending on user).`

## Method: Get
```
/api/completed
```
- Requires session cookie.
- Returns json of completed tasks.`

## Method: Get
```
/api/buddies
```
- Requires session cookie.
- Returns json of buddies and number of tasks completed ..etc.
