# Story map

![image](https://user-images.githubusercontent.com/55997843/153104028-92d0ff22-e8fa-440c-81d9-17e330534a19.png)

# Engine Architecture

## Engine Overview
![image](https://user-images.githubusercontent.com/97640033/153103899-01b66dd7-6416-49aa-9312-627dc1678366.png)

The frontend will be built using Swift and SwiftUI. Upon opening the app, the frontend will utilize the Multipeer Connectivity Framework provided by Apple to create a peer-to-peer connection to other users in its vicinity. Once a connection between users has been established, the connection will transfer the two users’ unique identifiers between them. The frontend will make an API request to the backend server, running a Flask App, sending the unique identifiers that it received. The backend server then retrieves those users’ information from our MySQL database, which are then processed by our filtering system, before returning the desired user profiles to the frontend to be displayed to the user.

## Backend/API Architecture
![image](https://user-images.githubusercontent.com/97640033/153110363-ef1dc70c-f5cf-4480-9640-6f95577d68c4.png)

### Filtering System
Our filtering system uses a decision tree to predict potential matches among users. The branches in our decision tree will be represented by a combination of the user's and potential match’s information, and each leaf will decide whether the two users are a potential match. For each profile that a user receives via our peer to peer connection, we will filter that profile against the user’s own profile using our proprietary decision tree algorithm, only showing the user the profiles where there is a perceived strong match.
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


   

   
