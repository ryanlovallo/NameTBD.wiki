### API Routes

As specified above, our frontend will communicated with our engine utilizing HTTP requests done through Swift. From there, Flask will route the request to the correct APIs. Our engine will contain the following API's:

#### /api/users/view_
This route will be used for the initial query for nearby user profiles. A list of nearby userID's will be sent to this API, and using this list, the API will query the USERS table to get the information of the users. The information of these users will be sent to the filtering algorithm in order to collect the correct profiles to send back to the frontend. After the filtering system has completed, all user profiles that have been deemed a match will be sent back to frontend to be displayed.

#### /api/users/like
Once profiles have displayed on the user side by the frontend, there will be an option to "like" a users profile. When a like is given to a profile, a request will be sent to this API in order to save the liked profile. This API will write to the SAVED-PROFILES table, saving the user's ID as well as the user ID of the profile you have liked. 

#### /api/settings
This API will allow you to change your profile as well as your preferences. The frontend will have a "settings" view, and when a change is made, a request will be sent to this API. If the change involves the password, profile_picture, bio, or tags, a query will be sent to the USERS table in order to change to the updated settings. If the change involves the user preferences, a query will be the sent to the PREFERENCES tables to update the information.

#### /api/users/create
When first using the app, the user will be able to create a profile. After entering the correct information, the userID, password, profile picture, bio, and tags will be sent to the API via POST request. This API will then query the database to add a new row corresponding to the created profile.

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
