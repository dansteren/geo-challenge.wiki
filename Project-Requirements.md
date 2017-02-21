## Product Summary

Geo Challenge is an application that allows a person to create challenges and share them with the world.  Challenges created by the user are completed by reaching a certain geographic location or multiple locations.  The user can complete other challenges created by themselves or any other user and their achievements are documented. Users get points on each challenge completed. 

***

# About

The following list represents the minimum viable product that we expect to deliver at the end of the semester. Each feature listed here is essential to the project, and can be completed within our timeline. There are many more features we would like to add once we complete these basics.

***

# Features

## Authentication
It is necessary for a user to be authenticated in order to use the app, as each challenge (to be later explained) is linked to a user's account

### Login
- **(1.0)**  The login screen always appears the first time the application is opened after being downloaded
- **(1.1)**  The user cannot proceed to any other screens unless authenticated
- **(1.2)**  Once the user is logged in they will stay logged in by default unless they log out manually
- **(1.3)**  If the user is logged in, the login page will not appear when the app opens
- **(1.4)**  If the user has not created an account the user can create one by signing in with either their Google or Facebook accounts

### Create Account
- **(2.0)**  The user can choose to create an account with either Google or Facebook
- **(2.1)**  After the user authenticates with Google or Facebook (when creating an account) they are automatically logged in

## Challenges
Challenges are the main part of the game, users can create, view, and complete challenges completed by themselves or others.  Challenges are completed by reaching 1 or more geographic locations.

### Challenge Data:
- **(3.0)** Each challenge includes the following data:
  - **(3.0.0)**  A unique ID (not publicly visible)
  - **(3.0.1)**  A challenge description entered by the user who created the challenge
  - **(3.0.2)**  Content entered/uploaded by the user who created the challenge
  - **(3.0.3)**  A list of user's IDs who have completed the challenge
  - **(3.0.4)**  A list of locations objects containing each location's geographical coordinates and data entered by the user associated with each location
  - **(3.0.5)**  An expiration date
  

### Challenge Creation:
- **(4.0)**  All users have permission to create challenges
- **(4.1)**  All challenges created by any user are visible to all other geo challenge users
- **(4.2)**  A property associated with each challenge has an expiration date
  - **(4.2.0)**  If the user does not specify an expiration date the challenge will not expire
- **(4.3)**  When the user chooses to create a challenge they have different options
  - **(4.3.0)**  The two types of challenges are single point and multipoint challenges
  - **(4.3.1)**  The user does not have to specify whether they would like to create a single point or multi point challenge when starting the challenge creation process
    - **(4.3.1.0)**  The individual points within single point and multi point challenges do not differ from a user's perspective
    - **(4.3.1.1)**  Single point:
      - **(4.3.1.1.0)** to create a single point challenge the user is able publish their challenge after specifying one geographic point and adding data to it
      - **(4.3.1.1.1)**   In order to complete the challenge the user only has to reach a single point
    - **(4.2.1.2)**   Multi point:
      - **(4.2.1.2.0)**   Designated route of sequential points
      - **(4.2.1.2.1)**   All points visible
      - **(4.2.1.2.2)**   There is a specified order
      - **(4.2.1.2.3)**   The user must reach every point in the specified order in order to complete the challenge
    - **(4.3.1.3)**   The creator can add content at the locations of the challenges (can add data to each point in a multipoint challenge)
      - **(4.3.1.3.0)**  Allowed content types include
        - **(4.3.1.3.0.0)**  Text
          - **(4.3.1.3.0.0.0)**  There is the field wherein a user can insert text
        - **(4.3.1.3.0.1.0)**  Images
          - **(4.3.1.3.0.1.0.0)**  There is an upload button which allows the user to upload and image
        - **(4.3.1.3.0.2.0)**  Video
          - **(4.3.1.3.0.2.0.0)**  The upload button also allows the user to upload video
      - **(4.3.1.3.1)**  Their is a size limit imposed (TBD), any uploads larger than permitted will be rejected

### Challenge Completion:
  - **(5.0)**  The user must be within 25 feet of the specified location(s) in order to complete a challenge
  - **(5.1)**  When a challenge is completed:
    - **(5.1.0)**  The user is notified that the challenge has been completed (within  the app, not a push notification)
    - **(5.1.2)**  The challenge is added to the list of the user's achievements
    - **(5.1.3)**  The user's alias is added to the list of users who have completed  the specific challenge

### Viewing Challenges created by others:
- **(6.0)**   There is a List View accessible from the user's main page that can show challenges sorted by:
  - **(6.0.0)**   Trending
  - **(6.0.1)**   Nearby
  - **(6.0.2)**   Most recently created
- **(6.1)**   Map view
  - **(6.1.0)**   This is the default view
  - **(6.1.1)**   User can view map regardless of internet connectivity
  - **(6.1.2)**   The quantity of challenges visible on the screen at one time are regulated
  - **(6.1.3)**   The challenges shown are prioritized by popularity and the user's history
- **(6.2)**   View challenge details
  - **(6.2.0)**   All content entered by the creator
  - **(6.2.1)**   List of people who have completed it with a total count
  - **(6.2.2)**   The user can choose to add the challenge to their list of current challenges
  - **(6.2.3)**   The user can choose to make the challenge their current active challenge if no other challenges are active
    - **(6.2.3.0)**  When the user makes a challenge their current active challenge the  challenge is also added to the list of the user's current challenges

## Users

A new user is created each time a person creates an account through Google or Facebook, not much personal information will be stored as it will not be necessary

### User data that can be viewed publicly:
- **(7.0)**   The user's display name
- **(7.1)**   The user's display name
- **(7.2)**   List View of challenges the user has created
- **(7.3)**   List View of challenges the user has completed (achievements)
- **(7.4)**   Current challenges
  - **(7.4.0)**   A list of challenges the user would like to complete
    - **(7.4.0.0)**   Within the current challenges there is one single active challenge
      - **(7.4.0.0.0)**   The user can only have one active challenge at a time

### User data that is not publicly visible:
  - **(7.0.0)**   A unique ID
  - **(7.0.1)**   The user's email
  - **(7.0.2)**   The date the account was created by the user