
| Use Case ID | 00.01 |  
| :--- | :--- |  
|**User Stories** |   |  
|**Use Case Name** | UserLogin | 
|**Participating Actors** | App User, System  |
|**Goal**| Login user into their profile  |
|**Trigger**| User runs the app  |
|**Precondition**| User knows their login username | 
|**Postcondition**| On success, the user is logged in.  |
|**Basic Flow** |  1) System prompts user with the login screen  <br> 2) User inputs their username and selects the login button  <br> 3) System displays the main menu screen for the user  |   
|**Exceptions** | 3) If the user's username is invalid  <br> 3.1) System displays an error  <br> 3.2) System returns to step 3  |  
|**Qualities**|  
|**Constraints**|  
|**Includes**|  
|**Extends**|  
|**Related Artifacts**|  
|**Notes**|  
|**Open Issues**| 
  
___    
    
| Use Case ID | 01.01 |  
| :--- | :--- |  
|**User Stories**| 01.01.01, 01.06.01  |
|**Use Case Name**| HabitAdd  |
|**Participating Actors**| App User, System  |
|**Goal**| User adds a habit to their profile  |
|**Trigger**| User selects the add habit option  |
|**Precondition**| User has logged in and knows the title, reason, and start date of the habit they wish to create  |
|**Postcondition**| On success, habit is created and is displayed in the list of habits  |
|**Basic Flow**| 1) System prompts user with main menu screen and to select an option <br> 2) User selects the add habit option <br> 3) System prompts the user for a title, reason, and start date for the habit <br> 4) User inputs the information and selects the create option <br> 5) System uses the given information to create a new habit for the user|
|**Exceptions**| 4) If user input is invalid <br> 4.1) System displays an error <br> 4.2) System returns to step 4|
|**Qualities**|  
|**Constraints**|  
|**Includes**|  
|**Extends**|  
|**Related Artifacts**|  
|**Notes**|  
|**Open Issues**|  
  
___    

| Use Case ID | 01.02 |  
| :--- | :--- |  
|**User Stories**| 01.03.01, 01.04.01, 01.05.01  |
|**Use Case Name**| HabitView  |
|**Participating Actors**| App User, System | 
|**Goal**| User can view the details of a given habit as well as edit the details or delete it  |
|**Trigger**| User selects the view habit option  |
|**Precondition**| User has logged in  |
|**Postcondition**| On success, habit details are displayed, any edits are saved or the habit is deleted if chosen | 
|**Basic Flow**| 1) System prompts user with main menu screen and to select an option <br> 2) User selects the view habit option <br> 3) System displays the habits the user has made <br> 4) User selects the habit they wish to view <br> 5) System displays the details of the selected habit <br> 6) User may enter changes to the details of the habit to save or select the delete option <br> 7) System updates the details of the habit saved for the user or deletes the habit |
|**Exceptions**| 6) If user input is invalid  <br> 6.1) System displays an error  <br> 6.2) System returns to step 6  |
|**Qualities**|  
|**Constraints**|  
|**Includes**|  
|**Extends**|  
|**Related Artifacts**|  
|**Notes**|  
|**Open Issues**| 
  
___  
  
| Use Case ID | 01.03 |  
| :--- | :--- |  
|**User Stories**| 01.02.01  |
|**Use Case Name**| HabitSchedule  |
|**Participating Actors**| App User, System  |
|**Goal**| User adds or views a schedule of a selected habit  |
|**Trigger**| User selects the schedule option  |
|**Precondition**| User has logged in and knows the days of the week the habit is to be scheduled for  |
|**Postcondition**| On success, habit schedule is displayed and any edits saved to the habit  |
|**Basic Flow**| 1) System prompts user with main menu screen and to select an option <br> 2) User selects the view habit option <br> 3) System displays the habits the user has made <br> 4) User selects the habit they wish to view <br> 5) System displays the details of the selected habit <br> 6) User selects the schedule the habit will follow <br> 7) System updates the schedule for the selected habit |
|**Exceptions**| 
|**Qualities**|  
|**Constraints**|  
|**Includes**|  
|**Extends**|  
|**Related Artifacts**|  
|**Notes**|  
|**Open Issues**| 
  
___  
  
| Use Case ID | 01.04 |  
| :--- | :--- |  
|**User Stories**| 01.07.01  |
|**Use Case Name**| HabitToday  |
|**Participating Actors**| App User, System  |
|**Goal**| User views the habits that are scheduled for today | 
|**Trigger**| User selects the today's habits option  |
|**Precondition**| User has logged in   |
|**Postcondition**| On success, system displays a list of today's habits to the user  |
|**Basic Flow**| 1) System prompts user with main menu screen and to select an option <br> 2) User selects the today's habits option <br> 3) System displays the user's habits that are scheduled for today |
|**Exceptions**|  
|**Qualities**|  
|**Constraints**|  
|**Includes**|  
|**Extends**|  
|**Related Artifacts**|  
|**Notes**|  
|**Open Issues**| 
  
___  
  
| Use Case ID | 01.05 |  
| :--- | :--- |    
|**User Stories**| 01.08.01  |
|**Use Case Name**| HabitStatus  |
|**Participating Actors**| App User, System  |
|**Goal**| User views the status indicator for a given habit  |
|**Trigger**| User selects the habit status option  |
|**Precondition**| User has logged in  |
|**Postcondition**| On success, the status indication for the selected habit is displayed  |
|**Basic Flow**| 1) System prompts user with main menu screen and to select an option <br> 2) User selects the view habit option <br> 3) System displays the habits the user has made <br> 4) User selects the status option for a given habit <br> 5) System displays a diagram representing the how closely the user if following the schedule of the given habit|
|**Exceptions**|  
|**Qualities**|  
|**Constraints**|  
|**Includes**|  
|**Extends**|  
|**Related Artifacts**|  
|**Notes**|  
|**Open Issues**|   
  
___  

| Use Case ID | 02.01 |  
| :--- | :--- |    
|**User Stories**| 02.01.01, 02.02.01, 02.03.01, 02.07.01, 06.01.01  |
|**Use Case Name**| EventAdd  |
|**Participating Actors**| App User, System  |
|**Goal**| User adds a habit event to their profile  |
|**Trigger**| User selects the add habit event option  |
|**Precondition**| User has logged in   |
|**Postcondition**| On success, habit event is created  |
|**Basic Flow**| 1) System prompts user with main menu screen and to select an option <br> 2) User selects the add habit event option <br> 3) System prompts the user to optionally add a comment, photo, or location to the event <br> 4) User can optionally enter a comment, photo, or location to attach to the event <br> 5) System uses the given information to create a new habit event for the user |
|**Exceptions**| 4) If user input is invalid or the supplied image is larger than 65 K-bytes <br> 4.1) System displays an error <br> 4.2) System returns to step 4 |
|**Qualities**|  
|**Constraints**|  
|**Includes**|  
|**Extends**|  
|**Related Artifacts**|  
|**Notes**|  
|**Open Issues**|   
  
___    
   
| Use Case ID | 02.02 |  
| :--- | :--- |    
|**User Stories**| 02.04.01, 02.05.01, 02.06.01  |
|**Use Case Name**| EventView | 
|**Participating Actors**| App User, System  |
|**Goal**| User can view the details of a given habit as well as edit the details or delete it  |
|**Trigger**| User selects the view habit events option  |
|**Precondition**| User has logged in   |
|**Postcondition**| On success, habit event details are displayed, any edits are saved or the habit is deleted if chosen|  
|**Basic Flow**| 1) System prompts user with main menu screen and to select an option <br> 2) User selects the view habit events option <br> 3) System displays the habit events the user has made <br> 4) User selects the habit event they wish to view <br> 5) System displays the details of the selected habit event <br> 6) User may enter changes to the details of the habit event to save or select the delete option <br> 7) System updates the details of the habit event saved for the user or deletes the habit event |
|**Exceptions**| 6) If user input is invalid or the supplied image is larger than 65 K-bytes  <br> 6.1) System displays an error <br> 6.2) System returns to step 6 |
|**Qualities**|  
|**Constraints**|  
|**Includes**|  
|**Extends**|  
|**Related Artifacts**|  
|**Notes**|  
|**Open Issues**| 
  
___    
  
| Use Case ID | 03.01 |  
| :--- | :--- |    
|**User Stories**| 03.01.01  |
|**Use Case Name**| CreateProfile  |
|**Participating Actors**| App User, System  |
|**Goal**| Create a profile for a new user  |
|**Trigger**| User selects the new profile button  |
|**Precondition**| User knows their desired username  |
|**Postcondition**| On success, the new profile is created and the user is logged in|  
|**Basic Flow**| 1) System prompts user with the login screen <br> 2) User selects the new profile button <br> 3) System prompts the user for a username <br> 4) User inputs the information and selects the create profile button <br> 5) System uses the given username to create a new profile for the user |
|**Exceptions**| 5) If the user's input is invalid <br> 5.1) System displays an error <br> 5.2) System returns to step 3|  
|**Qualities**|  
|**Constraints**|  
|**Includes**|  
|**Extends**|  
|**Related Artifacts**|  
|**Notes**|  
|**Open Issues**| 
  
___  
  
| Use Case ID | 04.01 |  
| :--- | :--- |   
|**User Stories**| 04.01.01, 04.02.01, 02.03.01  |
|**Use Case Name**| HistoryView  |
|**Participating Actors**| App User, System  |
|**Goal**| User can view their habit event history which they can filter by habit type or a given word|  
|**Trigger**| User selects the history button  |
|**Basic Flow**| 1) System prompts user with main menu screen and to select an option <br> 2) User selects the history button <br> 3) System displays the user's habity event history in reverse chronological order alongside a search bar and habit type filter dropdown <br> 4) User may select a habit type or enters a keyword <br> 5) System adjusts displayed habit events to fit the filter  |
|**Exceptions**| 3) No habit events exist  <br> 3.1) System displays a message instead of the list  <br> 5) No habit event fits the given filter <br> 5.1) System displays a message instead of the list |  
|**Qualities**|  
|**Constraints**|  
|**Includes**|  
|**Extends**|  
|**Related Artifacts**|  
|**Notes**|  
|**Open Issues**| 
  
___  

| Use Case ID | 05.01 |  
| :--- | :--- |    
|**User Stories**| 05.01.01, 05.03.01  |
|**Use Case Name**| FollowedUsers  |
|**Participating Actors**| App User, System, User Database  |
|**Goal**| User can request to follow the status of all of another users habits by Username lookup, when that user grants permission, displays their habit statuses ordered by participant identifier and then habit title with all followed user habits. Followed users recent events for each habits are displayed reverse chronoligically by most recent event in a list|  
|**Trigger**| User selects the Follows button on the the Habit listview mainscreen  |
|**Precondition**| User is online  |
|**Postcondition**| A view displays all recent habit events of users the current user is following, and displays all followed user habits below as a list by user and habit alphabetically, with an unfollow button beside each username. When clicked these statuses or events are displayed in detail or isolation |  
|**Basic Flow**| 1) System displays the followed users screen <br> 2) User may select the follow requests or add requests button <br> 3) System indicates a follow has been granted or requested for the user near the add requests and follow requests button <br> 4) User may select a folowed habit status or habit event to view. <br> 5) When clicked a followed users status or event is displayed in isolation <br> 6) When clicked the add follow button prompts an obtion to type in a username <br> 7) When the user clicks 'Add' the users follow request is sent to the named users account <br> 8) When a user clicks unfollow, the user is prompted to confirm the unfollow <br> 9) Unfollowed user events and habit statuses are no longer displayed. |
|**Exceptions**| 5) System is not online <br> 5.1) No followed habit events exist <br> 5.2) Followed users have no habit statuses <br> 5.3) System displays an error for non-existent user|
|**Qualities**|  
|**Constraints**|  
|**Includes**|  
|**Extends**|  
|**Related Artifacts**|  
|**Notes**|  
|**Open Issues**| 
___  

| Use Case ID | 05.02 |  
| :--- | :--- |   
|**User Stories**| 05.01.01, 05.02.01 | 
|**Use Case Name**| RequestView  |
|**Participating Actors**| App User, System, Requesting App Users  |
|**Goal**| User can grant a another users request to follow the status of all of the users habits, when that user grants permission, the users online data for their habits and statuses are viewable within the the following user's Follow User Screen.|  
|**Trigger**| User selects the Follow Requests button on the Followed Users screen  |
|**Precondition**| User is online and on the Followed Users screen  |
|**Postcondition**| A view displays all recent habit follow requests with the option to deny or allow, and below displays the username of all users following that user chronologically|  
|**Basic Flow**| 1) System displays the follow Requests screen <br> 2) Screen displays a list of recieved requests reverse chronilogically <br> 3) User may select a request <br> 4) User may click the allow or deny request button <br> 5) Screen displays all active follows below the requests alphabetically|
|**Exceptions**| 5.1) System is not online <br> 5.2) The requesting user no longer exists <br> 5.3) There are no requests <br> 5.4) There are no followers |
|**Qualities**|  
|**Constraints**|  
|**Includes**|  
|**Extends**|  
|**Related Artifacts**|  
|**Notes**|  
|**Open Issues**| 

___
  
| Use Case ID | 06.01 |  
| :--- | :--- |  
|**User Stories**|  06.02.01  |
|**Use Case Name**| MapDisplayHistory  |
|**Participating Actors**| App User, System  |
|**Goal**| Display a map to the user that displays all of the habit events with locations that fit the given filter|  
|**Trigger**| User selects the map button on the history list screen | 
|**Precondition**| User has logged in  |
|**Postcondition**| A map is displayed with all of the habit events with locations that fit the given filter  |
|**Basic flow**| 1) System displays the history screen from UC 04.01 <br> 2) User selects the map button <br> 3) System displays a map with all of the habit events with locations that fit the given filter alongside buttons to switch the the other two modes, following and nearby|  
|**Exceptions**|  
|**Qualities**|  
|**Constraints**|  
|**Includes**|  
|**Extends**|  
|**Related Artifacts**|  
|**Notes**|  
|**Open Issues**| 
___
  
| Use Case ID | 06.02 |  
| :--- | :--- |    
|**User Stories**|  06.03.01  |
|**Use Case Name**| MapDisplayFollowing  |
|**Participating Actors**| App User, System  |
|**Goal**|  Display a map to the user that displays all of the recent events of users the user in question follows|  
|**Trigger**| User selects the map button on the following list screen  |
|**Precondition**| User had loggen in  |
|**Postcondition**| A map is displayed with all of the recent habit events of users the current user is following  |
|**Basic Flow**| 1) System displays the followed users screen <br> 2) User selects the map button <br> 3) System dispays a map of all of the recent habit events of users the current user is following  |  
|**Exceptions**|  
|**Qualities**|  
|**Constraints**|  
|**Includes**|  
|**Extends**|  
|**Related Artifacts**|  
|**Notes**|  
|**Open Issues**| US 06.03.01 is not well defined. How much time does 'recent' indicate?  |
  
___  
  
| Use Case ID | 06.03 |  
| :--- | :--- |    
|**User Stories**| 06.04.01  |
|**Use Case Name**| MapHighlightNearby  |
|**Participating Actors**| App User, System  |
|**Goal**| Highlight nearby habit events on the map  |
|**Trigger**| User selects the 'nearby' toggle on the map screen  |
|**Precondition**| User is on the map screen  |
|**Postcondition**| All habit events within 5km (if any) are highlighted  |
|**Basic Flow**| 1) System displays the map screen  <br> 2) User toggles on the nearby button <br> 3) System displays the map map with habit events within 5km highlighted|
|**Exceptions**|  
|**Qualities**|  
|**Constraints**|  
|**Includes**|  
|**Extends**|  
|**Related Artifacts**|  
|**Notes**|  
|**Open Issues**| 
___     
   
| Use Case ID | 07.01 |  
| :--- | :--- |     
|**User Stories**| 07.01.01  | 
|**Use Case Name**| GoOffline  | 
|**Participating Actors**| App User, System   |
|**Goal**| To manipulate habits including, but not limited to, adding, editting, and deleting habit events without connectivity; upon reconnection, events are synchronized |  
|**Trigger**| User disconnects from WiFi and/or mobile data network |   
|**Precondition**| WiFi and/or mobile data interrupt |   
|**Postcondition**| Added, editted, and deleted habits synchronize and become parallel to remote server data |   
|**Basic Flow**| 1) Wifi and/or mobile data interruption <br> 1.1) Added habit data stored client side <br> 1.1.1) Added habit data ID marked in client side data container <br> 1.2) Editted habit data revisions are stored client side <br> 1.2.1) Editted habit data ID stored in client side data container <br> 1.3) Deleted data removed from client side container <br> 1.3.1) Deleted habit data ID stored in a client side data container <br> 2) Wifi and/or mobile data connectivity resumes <br> 2.1) IDs marked in added data container pushed server side <br> 2.2) IDs marked in editted data container checked and compared for data discrepancies <br> 2.2.1) If client side data matches server side data <br> 2.2.1.1) client side data pushed server side and overwrites container <br> 2.3) IDs marked in deleted data container are checked server side to see if they exist <br> 2.2.1) If data ID exists server side, remove  data <br> 2.4) Clear all ID containers |     
|**Exceptions**| 1) Stability check <br> 1.1) If connectivity is intermittent, data push does not occur to prevent data corruption <br> 2) Data use check <br> 2.1) Check if user has allowed for data use or not <br> 2.1.1) If data use is prohibited, must wait for WiFi connection before synchronizing <br> 3) validation check <br> 3.1) If date of data additions, changes, or deletions are dated earlier than server side data for the same IDs <br> 3.1.1) Prompt user, asking if they want to push data anyways <br> 3.1.1.1) If accepted, push client side data to server side <br> 3.1.1.2) If denied, discard client side data, and download server side data |   
|**Qualities**|  
|**Constraints**|  
|**Includes**|  
|**Extends**|  
|**Related Artifacts**|  
|**Notes**|  
|**Open Issues**| 1) US 07.01.01 will require the use of the following imports: <br> a) ContentProvider framework, which  stores data <br> b) SyncAdapter framework, which  bridges the client to server. This allows the user to obtain server data to be put into the ContentProvider <br> c) ContentResolver frameworkwhich allows synchronization of the SyncAdapter and the ContentProvider <br> 2) ContentProvider must be checked for a unique identifier, this is done under the ContentAuthority framework |  
___  
  
| Use Case ID | 08.01 |  
| :--- | :--- |    
|**User Stories**| n/a  |
|**Use Case Name**| Wow Factor  |
|**Participating Actors**| App User, System  |
|**Goal**| Display level status for user's habits  |
|**Trigger**| User logins and goes to the main menu  |
|**Precondition**| User is at the main menu and logged in  |
|**Postcondition**| All habits are shown with bronze, silver or gold medal indicating their level  |
|**Basic Flow**| 1) System displays the main menu screen with their habits and medals  <br> 2) User selects a habit to view information <br> 3) System displays information of that habit and its last event |
|**Exceptions**|  
|**Qualities**|  
|**Constraints**|  
|**Includes**|  
|**Extends**|  
|**Related Artifacts**|  
|**Notes**|  
|**Open Issues**|  
