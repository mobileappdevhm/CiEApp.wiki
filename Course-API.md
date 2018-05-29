
**API calls that we need, but don't exist yet:**
 
 **1.** GET api3/Courses/GetAllCourses\
 **2.** GET api3/Courses/GetCourse?ID={CourseID}\
 **3.** GET api3/Faculty/GetAllCourses?ID={FacultyID}\
 **4.** POST api3/Courses/ApplyForCourse?id={courseID}&UserID={userID}\
 **5.** GET api3/Account/GetUserData?UserID={userID} (department, name, etc.)\
 **6.** GET api3/Account/GetCourses
 **7.** GET api2/Account/GetPersonalDatesSpan?UserId={UserId}&From={From}&Until={Until} TIMETABLE

***

**Return values that we would expect (in json):** <br>

 **1:** <br>{\
  &emsp;"Course": [\
   &emsp;{\
   &emsp;&emsp;“CourseId”: “sample string 1”,\
   &emsp;&emsp;“CourseName”: “sample string 2”,\
   &emsp;&emsp; “CourseLecturer”: “sample string 3”,\
   &emsp;&emsp;“CourseFaculty”: “sample number”,\
   &emsp;&emsp;“CourseStatus”: “sample string 4”,\
   &emsp;&emsp;“CourseDescription”: “sample string 5”,\
   &emsp;&emsp;“CourseFacultyAvailable”: [sample number2 (1-3 for green yellow red) ],\
   &emsp;&emsp;“CourseECTS”: “sample string 6”,\
   &emsp;&emsp;“AvailableSlots”: “sample number7”,\
   &emsp;&emsp;“Room”: “sample string 8”,\
   &emsp;}\
 &emsp; {\
  &emsp;&emsp;“CourseId”: “sample string 1”,\
  &emsp;&emsp;“CourseName”: “sample string 2”,\
  &emsp;&emsp;“CourseLecturer”: “sample string 3”,\
  &emsp;&emsp;“CourseFaculty”: “sample number”,\
  &emsp;&emsp;“CourseStatus”: “sample string 4”,\
  &emsp;&emsp;“CourseDescription”: “sample string 5”,\
  &emsp;&emsp;“CourseFacultyAvailable”: [sample number2 (1-3 for green yellow red) ],\
  &emsp;&emsp;“CourseECTS”: “sample string 6”,\
  &emsp;&emsp;“AvailableSlots”: “sample number2”,\
  &emsp;&emsp;“Room”: “sample string 6”,\
  &emsp;}\
 &emsp;{\
   &emsp;&emsp;“CourseId”: “sample string 1”,\
   &emsp;&emsp;“CourseName”: “sample string 2”,\
   &emsp;&emsp;“CourseLecturer”: “sample string 3”,\
   &emsp;&emsp;“CourseFaculty”: “sample number”,\
   &emsp;&emsp;“CourseStatus”: “sample string 4”,\
   &emsp;&emsp;“CourseDescription”: “sample string 5”,\
   &emsp;&emsp;“CourseFacultyAvailable”: [sample number2 (1-3 for green yellow red) ],\
   &emsp;&emsp;“CourseECTS”: “sample string 6”,\
   &emsp;&emsp;“AvailableSlots”: “sample number2”,\
   &emsp;&emsp;“Room”: “sample string 6”,\
  &emsp;}\
  &emsp;]\
}


 **2:** <br> {\
  &emsp;"Course": [\
    &emsp;{\
      &emsp;&emsp;“CourseId”: “sample string 1”,\
      &emsp;&emsp;“CourseName”: “sample string 2”,\
      &emsp;&emsp;“CourseLecturer”: “sample string 3”,\
      &emsp;&emsp;“CourseFaculty”: “sample number”,\
      &emsp;&emsp;“CourseStatus”: “sample string 4”,\
      &emsp;&emsp;“CourseDescription”: “sample string 5”,\
      &emsp;&emsp;“CourseFacultyAvailable”: [sample number2 (1-3 for green yellow red) ],\
      &emsp;&emsp;“CourseECTS”: “sample string 6”,\
      &emsp;&emsp;“AvailableSlots”: “sample number2”,\
      &emsp;&emsp;“Room”: “sample string 6”,\
    &emsp;&emsp;}\
  ]\
}

 **3:** Like 1. but depending on department

 **5:** <br>
{\
 &emsp;“User”:[\
  &emsp;{\
   &emsp;&emsp;“UserID”:”sample number1”\
   &emsp;&emsp;“UserName”:”sample String 2”\
   &emsp;&emsp;“UserFirstName”:”sample String 3”\
   &emsp;&emsp;“UserLastName”:”sample String 4”\
   &emsp;&emsp;“UserSemester”:”sample String 4”\
   &emsp;&emsp;“UserDepartment”:”fk01 - fk14”\
   &emsp;&emsp;“UserStatus”:”sample String5”\
   &emsp;&emsp;“UserAttendingCourses”:”sample List<String>”\
   &emsp;&emsp;“...”:”...”\
  &emsp;}\
 &emsp;]\
}


***


 **Contributers:** <br>
Oliver Hauser, ohauser@hm.edu <br>
Eduard Bartolovic <br>
Felix Peither

 **Comments:**
* I am missing the following information:
  - location of class (Campus & Building)
  - Days and Times of classes (list of days and times)
 
### if you have any further idea please comment here: