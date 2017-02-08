## Product Summary

Geo Challenge is an application that allows a person to create challenges and share them with the world.  Challenges created by the user are completed by reaching a certain geographic location or multiple locations.  The user can complete other challenges created by themselves or any other user and their achievements are documented.

## About

The following list represents the minimum viable product that we expect to deliver at the end of the semester. Each feature listed here is essential to the project, and can completed within our timeline. There are many more features we would like to add once we complete these basics.

## Features

- Login
  - the user cannot proceed unless authenticated
  - once the user is logged in they will stay logged in by default unless they log out manually
  - if the user is logged in the login page will not appear when the app opens
  - if the user has not created an account the user can create one
    - Create Account
      - The user can choose to create an account with either Google or Facebook
      - After the user authenticates with Google or Facebook when creating an account they are automatically logged in
    
- Challenges
  - Challenges are created by the user
  - Are publicly visible
  - Have an expiration date
    - If the user does not specify an expiration date the challenge will not expire
  - Challenge completion
    - the user must be within 25 feet of the specified location(s) in order to complete a challenge
    - when a challenge is completed:
      - the user is notified that the challenge has been completed (within the app, not a push notification)
      - the challenge is added to the list of the user's achievements
      - the user's alias is added to the list of users who have completed the specific challenge
  - Challenge creation process:
    - Two different types
        - single point
          - a single point challenge consists of the user having to reach a single point
        - multi point
          - designated route of sequential points
          - All points visible
          - There is a specified order
          - the user must reach every point in the specified order in order to complete the challenge
      - The creator can add content at the locations of the challenges (can add data to each point in a multipoint challenge)
        - Different type of content
            - Text
            - Video
            - Picture
      
- View challenges others have created
    - There is a List View accessible from the user's main page that can show challenges sorted by:
        - Trending
        - Nearby
        - Most recently created
    - Map view
        - This is the default view
        - User can view map regardless of internet connectivity
        - The quantity of challenges visible on the screen at one time are regulated
        - The challenges shown are prioritized by popularity and the user's history
    - View challenge details
        - All content entered by the creator
        - List of people who have completed it with a total count
        - The user can choose to add the challenge to their list of current challenges
        - The user can choose to make the challenge their current active challenge if no other challenges are active
          - when the user makes a challenge their current active challenge the challenge is also added to the list of the user's current challenges

- User Profile
    - The user's alias
    - List View of challenges the user has created
    - List View of challenges the user has completed (achievements)
    - Current challenges
      - challenges the user would look to complete
      - within the current challenges there is one single active challenge
        - the user can only have one active challenge at a time

***