# Interface Mockup:
![](https://raw.githubusercontent.com/CMPUT301F17T20/Habitivity/master/habitivity/UIdiagramArrows.png)

Without arrows:

![](https://github.com/CMPUT301F17T20/Habitivity/blob/master/habitivity/UIdiagram.png)

Layouts to redesign or remove:

MainMenuView and HabitToday and RecentHabits today: In the main menu two unique columns are featured at the top, the list of the habits for today and events accomplished today (These may further be integrated in a later version as a Habit for today can be accomplished and turned into a recent event).  The menu further includes a short version of the other user lists, including All My Habit's (Habitsview), Event History, and My follows (FollowedUsers page). all these pages can be accessed via. pressing the grey plus button by each row. At the bottom of the screen right the is a button to activate the addHabit screen to add a new habit. Furthermore, the user can prompt the edit or view habit/event status option buttons by selecting one of the habit event icons:

![](https://github.com/CMPUT301F17T20/Habitivity/blob/master/habitivity/HabitivityMMFollowsEventhistory.png)

MainMenuView: When the user has not selected a habit they can choose to add a new habit:

![](https://github.com/CMPUT301F17T20/Habitivity/blob/master/habitivity/HabitivityMMNew.png)

MainMenuView and goOffline: after the user is prompted that they are offline and their habits cand other online based views annot be accessed, the user is sent to the offline version of the main menu with the option to edit, add or delete a habit event offline to be synced later:

![](https://github.com/CMPUT301F17T20/Habitivity/blob/master/habitivity/HabitivityMMOFFLINE.png)

MainMenuView: When the user has selected a habit they can choose to edit or view that habit:

![](https://github.com/CMPUT301F17T20/Habitivity/blob/master/habitivity/HabitivityMMeditView.png)

Loadingview: If the user does not have an internal id that matches the server the user is  prompted to add a unique id for their phone to access their new account online server data:

![](https://github.com/CMPUT301F17T20/Habitivity/blob/master/habitivity/HabitivityNEWUSER.png)

Loadingview: If user clicks to access a view that requires online data and the user is not online, the app displays the following prompt. Once the the user clicks okay they are taken to the offline Main Menu;

![](https://github.com/CMPUT301F17T20/Habitivity/blob/master/habitivity/HabitivitySWITCHEDOFFLINE.png)

Loadingview: if the username is taken then the following prompt is displayed and the user is returned to the new user page once they press okay;

![](https://github.com/CMPUT301F17T20/Habitivity/blob/master/habitivity/HabitivityUSERTAKEN.png)

LoadingView: When the app starts it uses the internal data to confirm if the user had previously signed up to Habitivity, then attempts to log them into their online account. If they have logged in succesfully then their account info for the main menu, their habit events today, habits, and follows, are loaded to be displayed on the main screen:

![](https://github.com/CMPUT301F17T20/Habitivity/blob/master/habitivity/HabitivityLOADINGonline.png)

# Storyboard

![](https://github.com/CMPUT301F17T20/Habitivity/blob/master/habitivity/loading-screens.png)
![](https://github.com/CMPUT301F17T20/Habitivity/blob/master/habitivity/historyscreens.png)
![](https://github.com/CMPUT301F17T20/Habitivity/blob/master/habitivity/mapscreens.png)

