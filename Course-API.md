Time schedule for Mr. Hinz to implement the Course API: 

**Sprint 2:** 
* User login &#9989; available <br>
&ensp; Link: https://nine.wi.hm.edu/api2/Account/GetUserId?UserName={UserName}&Password={Password} <br>
&ensp; - Insert for {UserName} your HM E-Mail address <br>
&ensp; - Insert for {Password} the password you've chosen for your nine account <br>
&ensp; - Returns **userid** if **successful**. e.g. `userId:"00000aaa-aa00-00aa-0000-aaaa000a0aaa"` <br>
&ensp; - Returns an **empty string** if **failed**. e.g. `userId: ""` <br>
* Fetch user data &#10060; not yet available <br>
* Fetch course data  &#9989; available <br>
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
* Apply for courses (Lottery System) &#10060; not yet available <br>
* Course status (check if user/student received the course) &#10060; not yet available <br>

***
We'll update the wiki as soon as Mr. Hinz informs us about new api implementations. <br>
**Last edit: 4th, June 2018**
***

 **Contributors:** <br>
Oliver Hauser, ohauser@hm.edu <br>
Eduard Bartolovic <br>

 