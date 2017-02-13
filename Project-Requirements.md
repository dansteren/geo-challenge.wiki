## Product Summary

Geo Challenge is an application that allows a person to create challenges and share them with the world.  Challenges created by the user are completed by reaching a certain geographic location or multiple locations.  The user can complete other challenges created by themselves or any other user and their achievements are documented. Users get points on each challenge completed. 

## About

The following list represents the minimum viable product that we expect to deliver at the end of the semester. Each feature listed here is essential to the project, and can be completed within our timeline. There are many more features we would like to add once we complete these basics.

Features

**1.0**   Login
**1.1**   The user cannot proceed unless authenticated
**1.2**   Once the user is logged in they will stay logged in by default unless they log out manually
  	**1.3**   If the user is logged in, the login page will not appear when the app opens
  	**1.4**   If the user has not created an account the user can create one

**2.0**   Create Account
**2.1**   The user can choose to create an account with either Google or Facebook
**2.2**   After the user authenticates with Google or Facebook (when creating an account) they are automatically logged in

**3.0**    Create Challenges
 	**3.1**   Created by the user
  	**3.2**   Publicly visible
  	**3.3**   Have an expiration date
    		**3.3.1**   If the user does not specify an expiration date the challenge will not expire
  	**3.4**   Challenge creation process:
    		**3.4.1**   Two different types:
**3.4.1.1**    Single point (a single point challenge consists of the user having to reach a single point)
         			**3.4.1.2**    Multi point
          				**3.4.1.2.1**    Designated route of sequential points
          			 	**3.4.1.2.2**    All points visible
          				**3.4.1.2.3**    There is a specified order
**3.4.1.2.4**    The user must reach every point in the specified order in order to complete the challenge
**3.4.1.3**    The creator can add content at the locations of the challenges (can add data to each point in a multipoint challenge)
        				**3.4.1.3.1** Different types of content
            				Text
            				Video
            				Picture
  **4.0**   Challenge completion
**4.1**  The user must be within 25 feet of the specified location(s) in order to complete a challenge
    	**4.2**   When a challenge is completed:
**4.2.1**   The user is notified that the challenge has been completed (within  the app, not a push notification)
      		**4.2.2**   The challenge is added to the list of the user's achievements
**4.2.3**   The user's alias is added to the list of users who have completed  the specific challenge
      
**5.0**    View challenges others have created
**5.1**    There is a List View accessible from the user's main page that can show challenges sorted by:
        		**5.1.1**    Trending
        		**5.1.2**    Nearby
        		**5.1.3**    Most recently created
    	**5.2**    Map view
        		**5.2.1**    This is the default view
        		**5.2.2**    User can view map regardless of internet connectivity
        		**5.2.3**    The quantity of challenges visible on the screen at one time are regulated
        		**5.2.4**    The challenges shown are prioritized by popularity and the user's history
    	**5.3**    View challenge details
        		**5.3.1**    All content entered by the creator
        		**5.3.2**    List of people who have completed it with a total count
        		**5.3.3**    The user can choose to add the challenge to their list of current challenges
            **5.3.4**    The user can choose to make the challenge their current active challenge if no other challenges are active
          **5.3.4.1**   When the user makes a challenge their current active challenge the  challenge is also added to the list of the user's current challenges

**6.0**    User Profile
**6.1**    The user's name
**6.2**    List View of challenges the user has created
    	**6.3**    List View of challenges the user has completed (achievements)
    	**6.4**    Current challenges
      		**6.4.1**    Challenges the user would like to complete
      		**6.4.2**    Within the current challenges there is one single active challenge
         		**6.4.3**    The user can only have one active challenge at a time
