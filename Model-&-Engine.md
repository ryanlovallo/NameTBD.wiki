# Story map

![image](https://user-images.githubusercontent.com/55997843/153104028-92d0ff22-e8fa-440c-81d9-17e330534a19.png)

# Engine Architecture

## Engine Overview
![image](https://user-images.githubusercontent.com/97640033/153103899-01b66dd7-6416-49aa-9312-627dc1678366.png)

Our frontend will be built using Swift and SwiftUI. Upon opening the app, the frontend will utilize the Multipeer Connectivity Framework provided by Apple to connect to other users within the vicinity. The frontend will connect to the Flask server using https requests, sending GET and POST requests to different API's. On the backend, we will create a Flask app, using the Flask sessions and routing libraries to call APIs written in Once the connection between users has been established, the users will transfer their unique userID's to each other. The frontend will make a request to the backend Flask API server, with the lists of userID's connected with via JSON. The Flask server will process the request and send a query to the MySQL database, returning the desired user profiles to the frontend. 

## Backend/API Architecture
![image](https://user-images.githubusercontent.com/97640033/153110363-ef1dc70c-f5cf-4480-9640-6f95577d68c4.png)

### Filtering System
Our filtering system uses a decision tree to predict potential matches among users. The branches in our decision tree will be represented by a combination of the users preferences and the potential match’s attributes, and each leaf will decide whether the two users are a potential match. For each profile that a user receives via our peer to peer connection, we will filter that profile against the user’s own profile using our proprietary decision tree algorithm, only showing the user the profiles where there is a perceived strong match.
### Database Schema

We will host a MySQL relational database on our backend, with the following tables and schema:
    

    USERS
        + userID
        + password
        + profile picture
        + bio
        + tags

    SAVED-PROFILES
        + userID
        + saved_userID

    PREFERENCES
        + userID
        + employer
        + age 
        + gender
        + industry
        + education
        + city, state
        + interests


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

   

   
