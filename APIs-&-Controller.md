### API Routes

As specified above, our frontend will communicated with our engine utilizing HTTP requests done through Swift. From there, Flask will route the request to the correct APIs. Our engine will contain the following API's:

#### /api/getusers/
Request Type: GET
This route will be used for the initial query for nearby user profiles. A list of userID's will be sent to this API, and using this list, the API will query the USERS table to get the information of the users. The users that are returned from this query, represented in JSON, are then sent to be displayed on the frontend. [code](https://github.com/ryanlovallo/NameTBD/blob/main/backend/app/views.py#L12)

#### /api/likeprofile
Request Type: POST
Simple receives the userID of the current user, and the userID of another user, and adds into the SAVED databased the the current user likes the profile of the other. Returns nothing to the frontend.[code](https://github.com/ryanlovallo/NameTBD/blob/main/backend/app/views.py#L29)

#### /api/editprofile
Request Type: POST
This API allows a user to edit their profile. It receives the users current profile information, and any modification they would like to make,  in JSON, and updates the INFO table with all this information. It does not return anything to the frontend, but when a users page is displayed it is updated with the new information [code](https://github.com/ryanlovallo/NameTBD/blob/main/backend/app/views.py#L82)

#### /api/getprofile
Request Type: GET
Simply queries the USER and INFO tables, and returns to the frontend all the data that is to be displayed on a user's profile page in JSON. The frontend does the rest. [code](https://github.com/ryanlovallo/NameTBD/blob/main/backend/app/views.py#L106)

#### /api/getNearbyProfile
Request Type: GET
Receives the userID of a nearby profile, and queries the USER and INFO tables for that user's information to be displayed. It then decides wheat level of match the nearby user is with the current user, and send the user's information, along with the match level, to the frontend in JSON to be displayed to the user.[code](https://github.com/ryanlovallo/NameTBD/blob/main/backend/app/views.py#L122)


#### /api/getlikes
Request Type: GET
Receives a userID, and queries the SAVED table for a list of the users the current user has liked, and then queries the USER and INFO tables for those users' information, and returns that information to the frontend in JSON. [code](https://github.com/ryanlovallo/NameTBD/blob/main/backend/app/views.py#L122)

