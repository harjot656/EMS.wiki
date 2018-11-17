|Type of testing|Identified|Running|Passing|
|---------------|----------|-------|-------|
|1. Functional testing|7|7|7|
|2. Back-end testing --> Unit test cases -- In conjunction with function testing (test Rest-API calls) |10 |10 |10 |
|2.1 Back-end testing -->Schema Testing -- In conjunction with acceptance testing.|3 |3 |3 |
|3. Acceptance testing| 9| 9| 9|

**Functional testing:** The system is completely functional tested. Functional testing was done to make sure that all the critical scenarios are working properly.
_For Example_: Login,Logout, Edit employee, Delete employee etc.

**Back-end testing:** The system's back end is tested using two different ways
* Unit testing: Unit testing was done to make sure all the RestAPI calls for the system are doing the required tasks. System was thoroughly tested if all the controller views are working properly. 
_For Example_: GetReport, AddAttendance, SaveEmployee etc.
* Schema  testing: Schema testing was done in conjunction with acceptance testing. When the user was performing in the acceptance session, all the nodes in the firebase database were checked in real-time if data is read/write properly. The system has three main nodes (tables)--admin, employee & employee_attendance and all the three nodes(table)s are reading & writing data with no errors.

**Acceptance testing:** 


Running Functional test. (Tilldate)
1. testLogin()
2. testLogout()
3. testEmployeeedit() //Add employee
4. testGetattendance()
 

