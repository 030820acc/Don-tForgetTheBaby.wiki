We want users to be able to make dynamic lists of their tasks for each day. 
--needs crud operations for each list a user creates that do not affect the other tasks and lists 

They should have the ability to make multiple lists for different goals and find each task quickly using the search bar. 
--needs a working search bar 
--needs a way to access multiple separate lists and create and delete them

additional goals

They should be able to add priority levels to tasks to change the order of the lists and have a high priority list made from the tasks that are listed as highest priority.]
--needs keywords associated with each task on a list that can be used to create smart lists out the tasks that all share that tag



# User Stories

## Login to account
User Wants to login to existing account with username and password.
User will click “log in” and be redirected to the login page
On login page, if user enters correct credentials, user will be logged in and redirected to their homepage.
(User only has access to their homepage.)
If user enters the wrong credentials, then the user will be alerted (Sorry, that wasn't a valid login. Please try again.) and form will be cleared.


## Sign up for a new account
User wants to sign-up for a new account
User will click on “Sign up link”
User will be redirected to sign up page (path: “users/signup”)
User will be prompted to fill out forms that include preferred first name, last name, username, email, password, and confirm password.
If user enters invalid credentials during sign up, they will be alerted of what credential was invalid and that credential will be cleared. (a live alert will appear if the username is an available username).
User will then click sign up button to complete signup and be redirected to their homepage. 
(path: “users/:username”)


## Demo Mode
User wants to access site without sign-up or logging in to an existing account
User will click demo button and be redirected to demo homepage that will give them access to the website’s functions



## User wants to logout
User will click logout button in order to logout of account
Will be redirected to site homepage


## User wants to view list
Logged-in user wants to see all list that they have created.


## User wants to create a list
Logged-in user wants to create a new list.


## User wants to edit a list
Logged-in user wants to edit a list that they have already created.


## User wants to delete a list
Logged-in user wants to delete a list that they have created.


## View task
Logged-in user wants to see all task that they have created


## Create task
Logged-in user wants to create a new task

## Edit a task
Logged-in user wants to edit a task that already exists


## Delete a task
Logged-in user wants to delete a task that already exists.


## Search for task or list
Logged-in user wants to search for existing task or list
