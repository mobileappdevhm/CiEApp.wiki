# PRODUCT BACKLOG / USER STORIES
_**Labels**: basic features, login, timetable, course registration, bookmarking_

## General

&nbsp; |  Scroll list of courses
--- | ---
Motivation | As a user, I want to see a list of courses and be able to scroll through them. 
Acceptance criteria | Visible list of courses with name and basic information. <br> Be able to scroll down through them.
Labels | basic features

&nbsp; | View description of classes
--- | ---
Motivation | As a user, I want to be able to tap on a course and see its description, and all other relevant details about it. 
Acceptance criteria | Description box pops up when the course is tapped. <br> Includes course description, day, time, lecturer’s contact info, contact button, ECTS, hours per week, and all other stored details.
Labels | basic features

&nbsp; | View campus / location of courses 
--- | ---
Motivation | As a user, I want to be able see campus / location of courses. 
Acceptance criteria | Campus location information visible.
Labels | basic features

&nbsp; | View Lecturers contact data
--- | ---
Motivation | As a user, I want to be able to see contact details of every lecturer, and be able to contact them easily.
Acceptance criteria | Contact information visible. <br> Information is accurate.
Labels | 
Comments | Optional features could include having in-app contact methods. <br> This feature could be included in the description of classes, according to the horizontal prototype.


&nbsp; | Bookmark courses
--- | ---
Motivation | As a user, I want to be able to bookmark the courses I am interested in, and be able to see a list of all the courses I have bookmarked.
Acceptance criteria | Button or gesture that bookmarks a course and offers visual feedback on completed action. <br> List of bookmarked courses visible and scrollable.
Labels | bookmarking

&nbsp; | Shopping cart
--- | ---
Motivation | As a user, I want to be able to add courses to the shopping cart, and then be able to submit my shopping cart selection for registration.
Acceptance criteria | Button or gesture that adds a course to the shopping cart and visual feedback on completed action. <br> Scrollable list of courses in the shopping cart. <br> Button to submit the course list for registration (actual registration is a separate user story).
Labels | bookmarking
Comments | Can be merged with the bookmarks (one could complete registration from the bookmarks view instead of creating an extra shopping cart list for it). It has been a controversial feature. Feel free to detail a better approach in your own issue, and add a comment here. <br> The registration process per se is a separate user story, see course registration section below.


## Course Registration

&nbsp; | Sign up for courses
--- | ---
Motivation | As a user, I want to be able to register the selected courses (in the shopping cart or favs list, depending on implementation).
Acceptance criteria | Submission of the courses to the corresponding registration authority possible. <br> Visual feedback on result of submission attempt (correct or failed). <br> Instructions to follow after finishing the action: <br> On success, if further actions on Primuss or elsewhere necessary, detail them. <br> On failure, tell user to try again later or advice on how to possibly solve the issue. <br> Alerts when there are conflicts between courses.
Labels | course registration


## Keeping track of credits

&nbsp; | Keep track of accumulated credits
--- | ---
Motivation | As a local student taking courses in english, I want to be able to track how many credits I have earned and still need in order to obtain my certification.
Acceptance criteria | Visual information displaying progress. <br> Shows number of completed credits, completed courses, and remaining credits.
Labels | certificate


&nbsp; | See timetable for CiE this semester 
--- | ---
Motivation | As a user, I want to be able to see the timetable of the courses I’m taking. 
Acceptance criteria | Visible timetable containing courses enrolled in this semester. <br> Export button for exporting the timetable to iCal, pdf, etc.
Labels | basic features


&nbsp; | View courses enrolled in previous semesters
--- | ---
Motivation | As a local student I want to be able to see which courses I already took.
Acceptance criteria | List of courses the user enrolled in previous semesters visible.
Labels | certificate


