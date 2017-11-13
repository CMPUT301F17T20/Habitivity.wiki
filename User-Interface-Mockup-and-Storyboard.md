# Interface Mockup:

![](https://github.com/CMPUT301F17T20/Habitivity/blob/master/habitivity/UIdiagram.png)

LoadingView: If they have an account the user is prompted with the welcome screen:

![](https://github.com/CMPUT301F17T20/Habitivity/blob/master/habitivity/HabitivityLOADED.png)


MainMenuView and HabitToday and RecentHabits today: In the main menu two unique columns are featured at the top, the list of the habits for today and events accomplished today (These may further be integrated in a later version as a Habit for today can be accomplished and turned into a recent event).  The menu further includes a short version of the other user lists, including All My Habit's (Habitsview), Event History, and My follows (FollowedUsers page). all these pages can be accessed via. pressing the grey plus button by each row. At the bottom of the screen right the is a button to activate the addHabit screen to add a new habit. Furthermore, the user can prompt the edit or view habit/event status option buttons by selecting one of the habit event icons:

![](https://github.com/CMPUT301F17T20/Habitivity/blob/master/habitivity/HabitivityMMFollowsEventhistory.png)

MainMenuView: When the user has not selected a habit they can choose to add a new habit:

![](https://github.com/CMPUT301F17T20/Habitivity/blob/master/habitivity/HabitivityMMNew.png)

MainMenuView and goOffline: after the user is prompted that they are offline and their habits cand other online based views annot be accessed, the user is sent to the offline version of the main menu with the option to edit, add or delete a habit event offline to be synced later:

![](https://github.com/CMPUT301F17T20/Habitivity/blob/master/habitivity/HabitivityMMOFFLINE.png)

MainMenuView: When the user has selected a habit they can choose to edit or view that habit:

![](https://github.com/CMPUT301F17T20/Habitivity/blob/master/habitivity/HabitivityMMeditView.png)

followedUsers: After clicking the plus in the main menu for the My follows row, a user can view the full list of his follows, listed alphabetically by user and then by habit, it also includes the followed users most recent events, which can be viewed on the map when the view map button is selected. User can request to follow the status of all of another users habits by Username lookup, when that user grants permission, displays their habit statuses ordered by participant identifier and then habit title with all followed user habits. Followed users recent events for each habits are displayed reverse chronologically by most recent event in a list. a user may also click on a another users habit to view its status diagram:

![](https://github.com/CMPUT301F17T20/Habitivity/blob/master/habitivity/HabitivityMyFollows.png)

Loadingview: If the user does not have an internal id that matches the server the user is  prompted to add a unique id for their phone to access their new account online server data:

![](https://github.com/CMPUT301F17T20/Habitivity/blob/master/habitivity/HabitivityNEWUSER.png)

Loadingview: If user clicks to access a view that requires online data and the user is not online, the app displays the following prompt. Once the the user clicks okay they are taken to the offline Main Menu;

![](https://github.com/CMPUT301F17T20/Habitivity/blob/master/habitivity/HabitivitySWITCHEDOFFLINE.png)

Loadingview: if the username is taken then the following prompt is displayed and the user is returned to the new user page once they press okay;

![](https://github.com/CMPUT301F17T20/Habitivity/blob/master/habitivity/HabitivityUSERTAKEN.png)

HistoryView: In HistoryView, the user accesses their past events in reverse chronological order. Then one can click on one to view it's details and edit, or they can use the searchbar. By selecting the searchbar, the user can filter their Habit events by habit via the dropdown list, or type a keyword to search for in the saved events comment text.
![](https://github.com/CMPUT301F17T20/Habitivity/blob/master/habitivity/HabitivityEventHistALL.png)

The dropdown Habit filter, and keyword search, with resulting events for keyword and filter "B" showing two "B habit" events:

![](https://github.com/CMPUT301F17T20/Habitivity/blob/master/habitivity/HabitivityEventHistSearch.png?raw=true)
![](https://github.com/CMPUT301F17T20/Habitivity/blob/master/habitivity/HabitivityEventHistFind.png)

The result when the keyword "t-rex..." and filter for habit named "c" shows no result:
![](https://github.com/CMPUT301F17T20/Habitivity/blob/master/habitivity/HabitivityEventHistNoresult.png?raw=true)

MapDisplayFollowing: when one clicks view map on the Follows page, the map pops up with all recent events created witha current location highlighted. A user may also select "within 5km" to see those Followed events that only occur within 5km of the users current location, if they have location services on:

![](https://github.com/CMPUT301F17T20/Habitivity/blob/master/habitivity/HabitivityFollowMapHighlight.png?raw=true)

RequestView: When the user selects the follow requests button on the FollowedUsers page, the menu displays a list of pending follow requests they made, followed by requests to follow them by other users which they can accept or deny, and then a list of the users following them, with the options to stop them from following:

![](https://github.com/CMPUT301F17T20/Habitivity/blob/master/habitivity/HabitivityFollowRequests.png?raw=true)

HabitEdit and HabitSchedule: When a user highlights a habit from the main page and clicks the edit habit button or clicks the edit habit button from the Status view page the user can edit the name, colour, reason and scheduled days of a particular habit they've created:

![](https://github.com/CMPUT301F17T20/Habitivity/blob/master/habitivity/HabitivityHabitEdit.png)

EventEdit and EventView: When a habit Event is selected to view from the main menu or from the event history, the user is given the option to add an image and the users current location if not set during creation, or edit all including the 20 character comment:

![](https://github.com/CMPUT301F17T20/Habitivity/blob/master/habitivity/HabitivityHabitEvent.png)

A habit event once an image and current location has been added, with prompts in the edit page which request the users location service, camera, or photos:

![](https://github.com/CMPUT301F17T20/Habitivity/blob/master/habitivity/HabitivityHabitEventwImages.png)

EventEdit: Edit/add the comment, set the image and the location and event habit type:

![](https://github.com/CMPUT301F17T20/Habitivity/blob/master/habitivity/HabitivityHabitEventEdit.png)



EventAdd: When a user clicks the greyed empty square with the white plus in the Today's Events Recent Events list on the main menu, the user can create a new event for a habit which they have completed. the user can then select from the drop down menu the habit type for which the event has accomplished, add an image and current location with the appropriate photos or camera, and current location access request. The user can then add an optional comment of 20 characters for their event, and save:

![](https://github.com/CMPUT301F17T20/Habitivity/blob/master/habitivity/HabitivityHabitEventNew.png)

HabitAdd: When a user clicks the addhabit button displayed when a habit is not selected, the user can create a new habit which they want to complete. the user can then choose a color as the backdrop for that habit and it's events, they can type a name and reason for the habit in the text boxes, as well as select the days of the week for that habit, and save:

![](https://github.com/CMPUT301F17T20/Habitivity/blob/master/habitivity/HabitivityHabitNew.png)

HabitStatus and HabitSchedule: when the user clicks the view habit button at the bottom of the screen once a habit is selected in the main menu or the all Habit's HabitView page, the user can view a habit with the option to delete or edit, and see the the status of the habit and what events of the week have been completed indicating the users success in following their habit. The page lists the start date when the habit was created, the days which the user chose to do the habit, and the reason for the habit:

![](https://github.com/CMPUT301F17T20/Habitivity/blob/master/habitivity/HabitivityHabitStatus.png)


AllHabitView: When the user selects the gray plus to the right of the All habits row on the main menu the user enters the Habitview to View all Habits. A user sees the key details of the habit name, reason, days, and start time, as well the time of the last event completed. A user may click on a habit to go to it's status page or edit its details:

![](https://github.com/CMPUT301F17T20/Habitivity/blob/master/habitivity/HabitivityHabitViewALL.png)

MapDisplayHistory: Once aa user has filtered their event history in the HistoryView, the user may click the prompted view on map button to highlight on the map the locations of those searched events which had their location set:

![](https://github.com/CMPUT301F17T20/Habitivity/blob/master/habitivity/HabitivityHistoryMapHighlight.png)

LoadingView: When the app starts it uses the internal data to confirm if the user had previously signed up to Habitivity, then attempts to log them into their online account. If they have logged in succesfully then their account info for the main menu, their habit events today, habits, and follows, are loaded to be displayed on the main screen:

![](https://github.com/CMPUT301F17T20/Habitivity/blob/master/habitivity/HabitivityLOADINGonline.png)

# Storyboard

![](https://github.com/CMPUT301F17T20/Habitivity/blob/master/habitivity/loading-screens.png)
![](https://github.com/CMPUT301F17T20/Habitivity/blob/master/habitivity/historyscreens.png)
![](https://github.com/CMPUT301F17T20/Habitivity/blob/master/habitivity/mapscreens.png)

