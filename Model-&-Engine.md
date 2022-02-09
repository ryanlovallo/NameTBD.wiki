# Story map

![image](https://user-images.githubusercontent.com/55997843/153104028-92d0ff22-e8fa-440c-81d9-17e330534a19.png)

## Multipeer Connectivity

Our application will utilize [Apple’s Multipeer Connectivity Framework](https://developer.apple.com/documentation/multipeerconnectivity) which allows up to eight devices to connect to a single device at a time. The first time a user activates the app, an [MCPeerID](https://developer.apple.com/documentation/multipeerconnectivity/mcpeerid) will be created that is unique to the user. This identifier will be stored in our database, will remain constant, and can be used to initialize an [MCSession](https://developer.apple.com/documentation/multipeerconnectivity/mcsession) when the app is opened. MCPeerID’s will serve as a user’s UserID in the USERS table.

(UserID, MCPeerID, and Peer ID will all represent the same identifier)

### Profile Search

Our application will utilize the [MCBrowserViewController](https://developer.apple.com/documentation/multipeerconnectivity/mcbrowserviewcontroller) class to view users in the area. The delegate object of type [MCBrowserViewControllerDelegate](https://developer.apple.com/documentation/multipeerconnectivity/mcbrowserviewcontrollerdelegate) will allow the application to access a list of all users available for an invitation. The front end will take this list of MCPeerIDs and send it in a request to the backend for filtering. No connection or information exchange needs to happen between devices. The backend will check the information in the database for these peer IDs against the user’s filter preferences to determine if the profile will then be sent. Since these peer IDs are unique to each user, they will correspond to the user’s actual unique ID in the database.

## Filtering and Information Exchange

The backend will receive a list of user ID’s nearby as well as the current user’s ID. Each user ID/main userID pair will be passed into our filtering algorithm to determine their compatibility. If both of the users’ profile information pass each other's filtered preferences, they will be sent a JSON of the opposite user’s profile.

## Viewing and Saving Matches

If our filtering algorithm decides that the users are compatible, each user will be able to view their matches along with an indication of how closely the profile matches their search criteria. If they decide that they would like to save a profile for viewing at a later time, they optionally can do so. This decision will be reflected in users table in the database, which will determine which profiles to load when users view their saved matches.


After the filtering algorithm determines compatibility, each user will be sent the other's profile. Users have the option to either save 
# Engine Architecture

## Engine Overview
![image](https://user-images.githubusercontent.com/97640033/153103899-01b66dd7-6416-49aa-9312-627dc1678366.png)

The frontend will be built using Swift and SwiftUI. Upon opening the app, the frontend will utilize the Multipeer Connectivity Framework provided by Apple to create a peer-to-peer connection to other users in its vicinity. Once a connection between users has been established, the connection will transfer the two users’ unique identifiers between them. The frontend will make an API request to the backend server, by running a Flask App and sending the unique identifiers that it received. The backend server then retrieves those users’ information from our MySQL database, which is then processed by our filtering system, before returning the desired user profiles to the frontend to be displayed to the user.

## Backend/API Architecture
![image](https://user-images.githubusercontent.com/97640033/153110363-ef1dc70c-f5cf-4480-9640-6f95577d68c4.png)

### Filtering System
Our filtering system uses a decision tree to predict potential matches among users. This decision tree will be trained on the attributes of pairs of people whom we know networked together successfully in the past, and will be validated using k-fold cross validation during training. The branches in our decision tree will be represented by a combination of the user's and potential match’s information, and each leaf will decide whether the two users are a potential match. For each profile that a user receives via our peer-to-peer connection, we will filter that profile against the user’s own profile using our proprietary decision tree algorithm, only showing the user the profiles where there is a perceived strong match.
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


   

   
