### API Routes

As specified above, our frontend will communicated with our engine utilizing HTTP requests done through Swift. From there, Flask will route the request to the correct APIs. Our engine will contain the following API's:

#### /api/getusers/
This route will be used for the initial query for nearby user profiles. A list of userID's will be sent to this API, and using this list, the API will query the USERS table to get the information of the users. The users that are returned from this query, represented in JSON, are then sent to be displayed on the frontend. [code](https://github.com/ryanlovallo/NameTBD/blob/main/backend/app/views.py#L12)

#### /api/likeprofile
Simple receives the userID of the current user, and the userID of another user, and adds into the SAVED databased the the current user likes the profile of the other. Returns nothing to the frontend.[code](https://github.com/ryanlovallo/NameTBD/blob/main/backend/app/views.py#L29)

#### /api/editprofile
This API allows a user to edit their profile. It receives the users current profile information, and any modification they would like to make,  in JSON, and updates the INFO table with all this information. It does not return anything to the frontend, but when a users page is displayed it is updated with the new information [code](https://github.com/ryanlovallo/NameTBD/blob/main/backend/app/views.py#L82)

#### /api/getprofile
Simply queries the USER and INFO tables, and returns to the frontend all the data that is to be displayed on a user's profile page in JSON. The frontend does the rest. [code](https://github.com/ryanlovallo/NameTBD/blob/main/backend/app/views.py#L106)

#### /api/getNearbyProfile
Receives the userID of a nearby profile, and queries the USER and INFO tables for that user's information to be displayed. It then decides wheat level of match the nearby user is with the current user, and send the user's information, along with the match level, to the frontend in JSON to be displayed to the user.[code](https://github.com/ryanlovallo/NameTBD/blob/main/backend/app/views.py#L122)


#### /api/getlikes
Receives a userID, and queries the SAVED table for a list of the users the current user has liked, and then queries the USER and INFO tables for those users' information, and returns that information to the frontend in JSON. [code](https://github.com/ryanlovallo/NameTBD/blob/main/backend/app/views.py#L122)

### API Request formats
#### ip/getusers/
Request type: GET
```
json format: {
    "ids": 

}
```
The frontend will send a **list** of nearby userID's (the MPC ID), with the json key being "ids". The back end will then send back a dictionary with a single key called 'users'. Under this user key will be a list of tuples, with each tuple corresponding to one users information. Each tuple will have all the information on a user in the following order: userID, username, phone number, email, password, bio, tags, profile picture.

#### ip/likeprofile/
Request type: POST
```
json format: {
  "userID":
  "liked":
}
```
This route will be used to add a like to another users the profile. The frontend will send a post request with a json containing two key-value pairs. The first key "userID", will contain the userID of the user that is liking the profile, and the "liked" key will contain the userID of the liked profile. 

#### ip/getlikes/
Request type: GET
```
json format: {
   "id":  
}
```
This route will return all of the profiles of the user's liked profiles. The frontend will send a GET request with a json containing one key value pair, with the key being called "id", and the value corresponding to that user's userID. The back end will then send back a dictionary with a single key called 'users'. Under this user key will be a list of tuples, with each tuple corresponding to one users information.

#### ip/createuser/
Request type: POST
```
json format: {
  'userID': integer,
  'password': string,
  'username': string,
  'number': string,
  'profpic': string,
  'email': string
}
```
This route will allow a user to register with the app's backend. The frontend will send a post request to the back end with the above json object. 

#### ip/getprofile/
Request type: GET
```
json format: {
  'id': integer
}
```
This route will allow for the fetching of the information of a single user. The front end will send a json object containing a single key, "id", with the corresponding value being the userID of the desired profile. The back end will return to the front end a dictionary containing the key "user", which will contain a tuple of the desired user's information, in the same order as getusers/ does. 
