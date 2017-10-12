Use Cases  
  
Use Case ID: 01.01  
User Stories: 01.01.01, 01.06.01  
Use Case Name: HabitAdd  
Participating Actors: App User, System  
Goal: User adds a habit to their profile  
Trigger: User selects the add habit option  
Precondition: User has logged in and knows the title, reason, and start date of the habit they wish to create  
Postcondition: On success, habit is created and is displayed in the list of habits  
Basic Flow:  
1) System prompts user with main menu screen and to select an option
2) User selects the add habit option
3) System prompts the user for a title, reason, and start date for the habit
4) User inputs the information and selects the create option
5) System uses the given information to create a new habit for the user

Exceptions:  
4) If user input is invalid  
4.1) System displays an error  
4.2) System returns to step 4  

Qualities:  
Constraints:  
Includes:  
Extends:  
Related Artifacts:  
Notes:  
Open Issues:  
  
___    

Use Case ID: 01.02  
User Stories: 01.03.01, 01.04.01, 01.05.01  
Use Case Name: HabitView  
Participating Actors: App User, System  
Goal: User can view the details of a given habit as well as edit the details or delete it  
Trigger: User selects the view habit option  
Precondition: User has logged in  
Postcondition: On success, habit details are displayed, any edits are saved or the habit is deleted if chosen  
Basic Flow:  
1) System prompts user with main menu screen and to select an option
2) User selects the view habit option
3) System displays the habits the user has made
4) User selects the habit they wish to view
5) System displays the details of the selected habit
6) User may enter changes to the details of the habit to save or select the delete option
7) System updates the details of the habit saved for the user or deletes the habit

Exceptions:  
6) If user input is invalid  
6.1) System displays an error  
6.2) System returns to step 6  

Qualities:  
Constraints:  
Includes:  
Extends:  
Related Artifacts:  
Notes:  
Open Issues:  
  
___  
  
Use Case ID: 01.03  
User Stories: 01.02.01  
Use Case Name: HabitSchedule  
Participating Actors: App User, System  
Goal: User adds or views a schedule of a selected habit  
Trigger: User selects the schedule option  
Precondition: User has logged in and knows the days of the week the habit is to be scheduled for  
Postcondition: On success, habit schedule is displayed and any edits saved to the habit  
Basic Flow:  
1) System prompts user with main menu screen and to select an option
2) User selects the view habit option
3) System displays the habits the user has made
4) User selects the habit they wish to view
5) System displays the details of the selected habit
6) User selects the schedule the habit will follow
7) System updates the schedule for the selected habit

Exceptions: 
Qualities:  
Constraints:  
Includes:  
Extends:  
Related Artifacts:  
Notes:  
Open Issues:  
  
___  
  
Use Case ID: 01.04  
User Stories: 01.07.01  
Use Case Name: HabitToday  
Participating Actors: App User, System  
Goal: User views the habits that are scheduled for today  
Trigger: User selects the today's habits option  
Precondition: User has logged in   
Postcondition: On success, system displays a list of today's habits to the user  
Basic Flow:  
1) System prompts user with main menu screen and to select an option
2) User selects the today's habits option
3) System displays the user's habits that are scheduled for today

Exceptions:  
Qualities:  
Constraints:  
Includes:  
Extends:  
Related Artifacts:  
Notes:  
Open Issues:  
  
___  
  
Use Case ID: 01.05  
User Stories: 01.08.01  
Use Case Name: HabitStatus  
Participating Actors: App User, System  
Goal: User views the status indicator for a given habit  
Trigger: User selects the habit status option  
Precondition: User has logged in  
Postcondition: On success, the status indication for the selected habit is displayed  
Basic Flow:  
1) System prompts user with main menu screen and to select an option
2) User selects the view habit option
3) System displays the habits the user has made
4) User selects the status option for a given habit
5) System displays a diagram representing the how closely the user if following the schedule of the given habit

Exceptions:  
Qualities:  
Constraints:  
Includes:  
Extends:  
Related Artifacts:  
Notes:  
Open Issues:  
  
___  

Use Case ID: 02.01  
User Stories: 02.01.01, 02.02.01, 02.03.01, 02.07.01, 06.01.01  
Use Case Name: EventAdd  
Participating Actors: App User, System  
Goal: User adds a habit event to their profile  
Trigger: User selects the add habit event option  
Precondition: User has logged in   
Postcondition: On success, habit event is created  
Basic Flow:  
1) System prompts user with main menu screen and to select an option
2) User selects the add habit event option
3) System prompts the user to optionally add a comment, photo, or location to the event
4) User can optionally enter a comment, photo, or location to attach to the event
5) System uses the given information to create a new habit event for the user

Exceptions:  
4) If user input is invalid or the supplied image is larger than 65 K-bytes  
4.1) System displays an error  
4.2) System returns to step 4  

Qualities:  
Constraints:  
Includes:  
Extends:  
Related Artifacts:  
Notes:  
Open Issues:  
  
___    
   
Use Case ID: 02.02  
User Stories: 02.04.01, 02.05.01, 02.06.01  
Use Case Name: EventView  
Participating Actors: App User, System  
Goal: User can view the details of a given habit as well as edit the details or delete it  
Trigger: User selects the view habit events option  
Precondition: User has logged in   
Postcondition: On success, habit event details are displayed, any edits are saved or the habit is deleted if chosen  
Basic Flow:  
1) System prompts user with main menu screen and to select an option
2) User selects the view habit events option
3) System displays the habit events the user has made
4) User selects the habit event they wish to view
5) System displays the details of the selected habit event
6) User may enter changes to the details of the habit event to save or select the delete option
7) System updates the details of the habit event saved for the user or deletes the habit event

Exceptions:  
6) If user input is invalid or the supplied image is larger than 65 K-bytes  
6.1) System displays an error  
6.2) System returns to step 6  

Qualities:  
Constraints:  
Includes:  
Extends:  
Related Artifacts:  
Notes:  
Open Issues:  
  
___    
  
Use Case ID: 03.01  
User Stories: 03.01.01  
Use Case Name: CreateProfile  
Participating Actors: App User, System  
Goal: Create a profile for a new user  
Trigger: User selects the new profile button  
Precondition: User knows their desired username  
Postcondition: On success, the new profile is created and the user is logged in.  
Basic Flow:  
1) System prompts user with the login screen  
2) User selects the new profile button  
3) System prompts the user for a username and password.  
4) User inputs the information and selects the create profile button  
5) System uses the given username and password to create a new profile for the user  
  
Exceptions:  
5) If the user's input is invalid or the given username exists  
5.1) System displays an error  
5.2) System returns to step 3  
  
Qualities:  
Constraints:  
Includes:  
Extends:  
Related Artifacts:  
Notes:  
Open Issues:  
  
___  
  
Use Case ID: 04.01  
User Stories: 04.01.01, 04.02.01, 02.03.01  
Use Case Name: HistoryView  
Participating Actors: App User, System  
Goal: User can view their habit event history which they can filter by habit type or a given word.  
Trigger: User selects the history button  
Basic Flow:  
1) System prompts user with main menu screen and to select an option  
2) User selects the history button  
3) System displays the user's habity event history in reverse chronological order alongside a search bar and habit type filter dropdown  
4) User may select a habit type or enters a keyword  
5) System adjusts displayed habit events to fit the filter  
  
Exceptions:  
3) No habit events exist  
3.1) System displays a message instead of the list  
5) No habit event fits the given filter  
5.1) System displays a message instead of the list  
  
Qualities:  
Constraints:  
Includes:  
Extends:  
Related Artifacts:  
Notes:  
Open Issues:  
  
___  
  
Use Case ID: 06.01  
User Stories:  06.02.01  
Use Case Name: MapDisplayHistory  
Participating Actors: App User, System  
Goal: Display a map to the user that displays all of the habit events with locations that fit the given filter  
Trigger: User selects the map button on the history list screen  
Precondition: User has logged in  
Postcondition: A map is displayed with all of the habit events with locations that fit the given filter  
Basic flow:  
1) System displays the history screen from UC 04.01  
2) User selects the map button
3) System displays a map with all of the habit events with locations that fit the given filter alongside buttons to switch the the other two modes, following and nearby.  
  
Exceptions:  
Qualities:  
Constraints:  
Includes:  
Extends:  
Related Artifacts:  
Notes:  
Open Issues:  
  
___  
  
Use Case ID: 06.02  
User Stories:  06.03.01  
Use Case Name: MapDisplayFollowing 
Participating Actors: App User, System  
Goal:  Display a map to the user that displays all of the recent events of users the user in question follows  
Trigger: User selects the map button on the following list screen  
Precondition: User had loggen in  
Postcondition: A map is displayed with all of the recent habit events of users the current user is following  
Basic Flow:  
1) System displays the followed users screen  
2) User selects the map button  
3) System dispays a map of all of the recent habit events of users the current user is following  
  
Exceptions:  
Qualities:  
Constraints:  
Includes:  
Extends:  
Related Artifacts:  
Notes:  
Open Issues: US 06.03.01 is not well defined. How much time does 'recent' indicate?  
  
___  
  
Use Case ID: 06.03  
User Stories: 06.04.01  
Use Case Name: MapHighlightNearby  
Participating Actors: App User, System  
Goal: Highlight nearby habit events on the map  
Trigger: User selects the 'nearby' toggle on the map screen  
Precondition: User is on the map screen  
Postcondition: All habit events within 5km (if any) are highlighted  
Basic Flow:  
1) System displays the map screen  
2) User toggles on the nearby button  
3) System displays the map map with habit events within 5km highlighted

Exceptions:  
Qualities:  
Constraints:  
Includes:  
Extends:  
Related Artifacts:  
Notes:  
Open Issues:  