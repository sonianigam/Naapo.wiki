Welcome to the Naapo wiki!

## Objective

Naapo (name to be changed) is an app that allows the user to choose several key locations and track the number of hours spent at each given location.  The user will be given the option to set goals (ie. 10 hours at Palo Alto YMCA by next Thursday), or merely just track the location for fun.  The user is motivated to use the app to become aware of how they spend their time, and optimize their time spent by achieving set goals. 


## Audience

I expect Naapo will target people ages 20-40 with busy, dynamic lives and that enjoy testing new mobile apps. The users will be interested in seeing how they spend their time in order to increase self-awareness and optimize the use of their time.  The users will not need to use the app each time they move location due to the use of geofencing.  Instead, I expect the users to check in whenever they have down time (lunch time, before sleeping, right when they wake up).

## Experience
I expect my user to have a bit of down time and are swapping through their applications out of interest.  He/she is curious to see how they have been spending time lately, so they open Naapo.  When they open the app, I expect they first go check their progress on each goal, and feel accomplished if they are doing well.  Moreover, for especially key locations I expect the user to go to the daily comparison, and see their time distribution over the course of the week- increasing self awareness.  As this process continues, it may inspire new locations of interest/goals, and in turn the user will go to the Main Screen and set them.  I want the users to gain a sense of self awareness, and accomplishment as they use Naapo to track their time usage and help achieve goals.

Initial setup:  Out of curiosity, and desire to increase self awareness/time optimization, the user will download this app.  After doing so, they will be directed to the login screen where they can choose to use Facebook or set up an account with an email address.  After logging in, the user will be directed to the Home screen where they will be encouraged to add locations.

## Technical

### External Services
Apple's Geofencing API: Core Location Framework

Realm (local storage for hours spent/location)

Parse (account storage)

Later Version:
graphic generating API's: This would be used to generate bar graphs of the user's time at each specific location on a weekly and daily basis (will be done on a later version, MVP will leverage table view).

### Screens
1. Login Screen: once logged in via email or FB this will transition to the Main Screen
2. Main Screen: will show each location being tracked. Next to each specific location there will be a pie chart depicting the tracked goal's progress (if set), and the number of hours spent on that particular day for each location. In the upper right corner there will be an option to add a new location: If you click on a particular location, you will transition to the Daily Page. If you click the add button, you will transition to the New Location Page.
3. New Location Page: Here the user will enter the name of the location, have a button to set the location's address on maps, and have the option to set a goal: If you click the "set address" button you will be directed to the Maps Page.  If you click "Track!" at the bottom or 'X' in the top right you will go to Main Screen.
4. Maps Page:  Here the user will set the address for the location on a screen that looks like Apple Maps (search bar, pin, current location option): If you click "Save!" or the back arrow you will be go to the New Location Page.
5. Daily Page: Here there will be a pie chart showing the location's goal's progress. Also it will say the number of hours completed and the goal number of hours set.  At the bottom of the page there will be a bar graph showing the number of hours spent at the location/day for the last week: If you hit the back button you will go to Main Page.  If you toggle to "Weekly" you will go to the Weekly Page.
6. Weekly Page: Everything is the same as the Daily Page, but the graph bar now shows the time spent/week for the last month: If you hit the back button you will go to the Main Page.

### Views/View Controllers/Classes
### Data Models

Classes

- User: stores account info whenever a user signs up
     - username
     - password
     - email
     - authData

- keyLocation: stores new key location set by the user, somewhat like a "post"
     - user
     - location
     - goal (bool)

## MVP Milestones

Week 1: 
- login page
- home table view page
- flow framework: set up goal summary page, new location page

Week 2:
- incorporate core location into new location page

Week 3:
- incorporate content into goal summary page 
