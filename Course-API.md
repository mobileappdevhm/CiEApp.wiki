For our project we use only the API's with the api/v2 route. The API's which are available under https://nine.wi.hm.edu/help are &#10071;**irrelevant**&#10071; for our project.

***

We'll update the wiki as soon as Mr. Hinz informs us about new api implementations. <br>
**Last edit: 21th, June 2018**

***

Time schedule for Mr. Hinz to implement the Course API: 

**Sprint 2:** 
* User login &#9989; available <br>
&ensp; Link: https://nine.wi.hm.edu/api/v2/account/login <br>
&ensp; - The API call has to be done via a **POST** request. <br>
&ensp; - username and password need to be send in the body (content-type: application/json).
```
{
   username: "test@hm.edu", //insert your own email address
   password: "mypassword", //insert your own password
}
```
&ensp; - The response will contain information about the student in JSON format. 
```
{
   "user": {
      "id": "00000aaa-aa00-00aa-0000-aaaa000a0aaa", //user id
      "firstName": "Max",
      "lastName": "Mustermann",
   },
   "curriculum": "WIM"  
}
```
* Fetch course data  &#9989; available <br>
&ensp; Link: https://nine.wi.hm.edu/Help/Api/GET-api-v2-courses-organiser-curriculum-semester <br>
&ensp; - Get explicit courses

&ensp; Link: https://nine.wi.hm.edu/api/v2/courses/FK%2013/CIE/SoSe%2018 <br>
&ensp; - Returns all courses in English (&#10071;**at the moment only for department 09**&#10071;) <br>
&ensp; - Responses have the following structure: <br>
```
0:
   id: "00000aaa-aa00-00aa-0000-aaaa000a0aaa"
   description: string
   isCoterie: boolean
   hasHomeBias: boolean
   correlations: […]
   dates: […]
   name: "Intercultural Management and Leadership"
   shortName: "Intcult Mgt and Ledership"
   actions: []
```
&ensp; - **isCoterie** and **hasHomeBias** can be used for the "traffic light system" (&#10071;**currently all courses are marked as green courses**&#10071;)<br>
&emsp; isCoterie: false && hasHomeBias: false -> green course  <br>
&emsp; isCoterie: false && hasHomeBias: true -> yellow course  <br>
&emsp; isCoterie: true && hasHomeBias: true -> red course  <br><br>
&ensp; - **correlations** shows for which study programs the course is available <br>
```
0:
   organiser: "FK 09" // department
   curriculum: "WIM" // abbreviation for study program
   actions: []
```
&ensp; - **dates** returns the date for every lecture in the semester 
```
0: //number of course element in semester
   begin: "20180427T140000Z"
   end: "20180427T190000Z"
   title: null
   isCanceled: false
   rooms: // location 
      0:
         number: "R 1.000"
         building: "R"
         campus: "Lothstrasse"
         actions: []
   lecturer: // professor
      0:
         title: null
         firstName: null
         lastName: string
         actions: []
   actions: []
```
***
**Sprint 3:**
* Apply for courses (Lottery System) &#9989; available <br>
* Course status &#9989; available <br>

Use this to register for courses:
https://nine.wi.hm.edu/Help/Api/POST-api-v2-courses-subscribe

Retrieve the courses you've applied for:
https://nine.wi.hm.edu/Help/Api/POST-api-v2-courses-subscriptions

 **Contributors:** <br>
Oliver Hauser, ohauser@hm.edu <br>
Eduard Bartolovic <br>

 