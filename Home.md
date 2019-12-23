# Movie Ticket Booking System

# Group Members

   * Saif Ullah Khan
   * Wisha Khurshid
   * Imran Khan

# Objective
       
    * To Familiarize with GitHub
    * To learn how to work in a team
    * To develop a system that could be used in cinemas
    * To Work with Version control system
    * To design a user friendly interface

#  Background
        This is a PPSD project, in which we are asked to develop a system of our choice while
using GitHub. This helps us in version control system while working in a group, because in 
groups there is a possibility that a member submit a code with some error. So to restore the 
previous version which is free from error we have to restore that commit.



#  Tasks
       The main functionalities that we want to achieve in this project are following:




  ## Data Entry 
        The first task is to make functions that take information about the movie from the user. 
This information is stored in the objects. Movie attributes are ID,Name,Show_Time,Show_date,Price,
Seats and movie format (2d or 3d). 


  ## Booking Seats
       Booking seats is in important function that book seats for the customer for a specific movie.
This function takes customer information like Name,Phone_number and numbers of seats the customer 
wants to reserved. This data is stored in the customer class object having a unique id (so the data 
could easily be extracted). This Function also keep a record of the available seats for all movies 
like if the customer wants to reserved 2 seats while available seats is only 1 so it will tell the
user about it.


  ## Edit Movie Data
      This function will edit the Movie information. This will take all the movie information from 
the user and edit them. This function need Movie ID as input in order to search for the required 
movie.


  ##  Display Movies
     This is simple function that display all the movie list.

  ##  Delete Movie
     This function take the movie ID as input, search for that movie and if the movie founds 
delete it other wise show error message (Movie does't exist). 

  ## Storing data
     While the most important thing that we focuses more in the project is to store the entire data
and restore them when the program restart so that all the data is again loaded in RAM. For this 
task we made two functions that stores and load all the information in TXT and load them again. 
  ### 1) Store_movieData            2) Load_movieData

## Tasks Divisions
    We divided all the tasks into three parts so that each group member can do their own work
and upload their codes.  