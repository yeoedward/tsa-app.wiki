#Welcome to the tsa-app wiki!

To run server:

- Install node dependencies. Use npm install in the src/ directory. ```npm install .```

- Run server using node server.js.

- To change port, modify config/config.json.

Here are the backend routes:

## Method: Post ```/api/login```
- userID=**user id**
- AccessToken=**access token**

## Method: Post ```/api/logout```

## Method: Post ```/api/checkin```
- Requires session cookie.
- task_id=\<task_id\>

## Method: Get ```/api/tasks```
- Requires session cookie.
- Returns all possible tasks (with different statuses depending on user).

## Method: Get ```/api/completed```
- Requires session cookie.
- Returns json of completed tasks.`

## Method: Get ```/api/buddies```
- Requires session cookie.
- Returns json of buddies and number of tasks completed ..etc.

## Method: Get ```/api/my_buddy```
- Requires session cookie.
- Returns json of my buddy info.


# Note
- if the user doesn't have a connected buddy (setup in backend), then most of the APIs should return error nicely