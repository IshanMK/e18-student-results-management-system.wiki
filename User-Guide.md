### Prerequisites
* MySQL running server
* JVM (Install JDK)
* Android Studio with Gradle
* Virtual Or Physical emulator above Android 5.5 installed

### Preparing Server Side
* Create the database by executing **[Database.sql](https://github.com/IshanMK/e18-student-results-management-system/blob/main/Databse%20Creation/Database.sql)** file
* Save **[Student_Reg](https://github.com/IshanMK/e18-student-results-management-system/tree/main/Student_Reg)** into server's file manager
* Get links to all the saved PHP files and replace the URL variables in [Background.java](https://github.com/IshanMK/e18-student-results-management-system/blob/eba42a8b94a2160b942afb0d1a40c762742ec9f3/StudentManagementSystem/app/src/main/java/com/example/studentmanagementsystem/Background.java)
![URLs](https://user-images.githubusercontent.com/73387606/169568169-627f7c14-ab95-428a-a032-0ea767f65ef1.png)

### Usage of Application
* User should enter their Registration Number as user name to login the system (Ex: If Reg. No. is E/01/001, user name for the system is 01001).
* Only admins can add courses to the system
* In the course registration if there are no projects, assignments or Mid or End exams for particular course, put 0 in respective fields.
* In EXPECTED GPA and COURSE REGISTRATION first course should be selected from the draw-down menu and then the OK button should be pressed to select that particular course for subsequent actions.

### Usage of Buttons
* ENTER MARKS – User can enter their marks for pre-registered courses.
* CURRENT GRADE - User can view their current GPA and rank
* EXPECTED GRADE – User can calculate expected GPA for next semesters to achieve preferred GPA.
* REQUIRED MARKS – The user can calculate the required marks for the selected subject to get the required marks.
* REGISTER COURSE – Register courses to the system (Only admins have this option)


