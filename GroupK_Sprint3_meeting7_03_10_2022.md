Thursday, 10th of March, 2022
=============================

Attended by : Nolan, Francis, Kelly, Joe, Agnes, Jimmy (via Discord), Emilie (via Discord)

_Quick description of where we are at (Nolan)._

Still to implement (more details at the end): 
---------------------------------------------
- Manage profile
- Add to cart 

Some explanations of what has been done so far during sprint 3: 
---------------------------------------------------------------
- Database: Francis and Nolan have successfully set it up.
- This database is connected to / works with / talks with an API which has also been successfully set up and by Nolan and Francis.
- This API also talks to the front end Via HTTP requests.
- What was previously called "Dummy data" is now replaced by the database (DB)
- How to access DB ? Use fetch (from React) inside App.js
- DB will have tables to isolate clients, admins, and items.
- DB works a little like a text, or XML file.

Tasks update & distribution:
---------------------------- 

- Make sure the front end handles the creation of an account and places it in DB.
- Placing orders (taking care of task dependencies, #82 and #86)
- Trouble shooting of website which currently keeps on loading (localhost3000) [EDIT : DONE! ]

_Moreover [1] :_
----------------

- Link sign up page to a request that will write a new account in the database (#87) : Agnes 
- Different tasks related to the creation of API end point and the database (order, new profile, update profile) (#82, #84, #92) : Francis
- Idem #92 : Nolan will help Francis
- #93 : Kelly (to clarify)
- #86 : Jimmy
- #89 : Emilie

[1] [https://dev.azure.com/fcastag/SOEN341-Shopping-Website/_sprints/taskboard/SOEN341-Shopping-Website%20Team/SOEN341-Shopping-Website/Sprint%202](https://dev.azure.com/fcastag/SOEN341-Shopping-Website/_sprints/taskboard/SOEN341-Shopping-Website%20Team/SOEN341-Shopping-Website/Sprint%202)

_Running out of time, more info shared on Discord whenever needed._

_NOTE : If code is under PR, accept it before modifying it.  Also, it is better to create new branches._