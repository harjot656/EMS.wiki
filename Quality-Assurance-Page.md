There system was tested with three different types of testing.

|Type of testing|Identified|Running|Passing|
|---------------|----------|-------|-------|
|1. Functional testing|7|7|7|
|2. Back-end testing --> Unit test cases -- In conjunction with function testing (test Rest-API calls) |10 |10 |10 |
|2.1 Back-end testing -->Schema Testing -- In conjunction with acceptance testing.|3 |3 |3 |
|3. Acceptance testing| 9| 9| 9|

**Functional testing:** The system is completely functional tested. Functional testing was done to make sure that all the critical scenarios are working properly.
_For Example_: Login, Logout, Edit employee, Delete employee etc.

**Back-end testing:** The system's back end is tested using two different ways
* **Unit testing:** Unit testing was done to make sure all the RestAPI calls for the system are doing the required tasks. System was thoroughly tested if all the controller views are working properly. 
_For Example_: GetReport, AddAttendance, SaveEmployee etc.
* **Schema  testing:** Schema testing was done in conjunction with acceptance testing. When the user was performing in the acceptance session, all the nodes in the firebase database were checked in real-time if data is read/write properly. The system has three main nodes (tables)--admin, employee & employee_attendance and all the three nodes(tables) are reading & writing data with no errors.
[Database_Schema](https://github.com/harjot656/EMS/wiki/Database-Schema)

**Acceptance testing:** User acceptance sessions were held to check if all the requirements are satisfied. All the below requirements are tested and were satisfied/passed during acceptance testing sessions. 
1. The system shall allow the user to login.
2. The system shall allow the user to add employee.
3. The system shall allow the user to mark-down attendance of each employee.
4. The system shall allow the user to select criteria for generating the report of each employee.
5. The system shall allow the user to generate report.
6. The system shall allow the user to print the generated report.
7. The system shall allow the user to edit employee.
8. The system shall allow the user to delete employee.
9. The system shall allow the user to logout.

### Quality Assurance Framework
The system is tested using PHPUnit. Laravel supports testing with PHPUnit. The system used PHPUnit to run all the unit tests & function tests.
Once everything is deployed on the Heroku server, the system is tested using command-line buy running the PHPUnit tests 
 
## Quality--Bug tracking.
||Bugs Identified|Bug Resolved|
|----------|----------|-------|
|1 November (Code Complete)|2|2|
|5 November (1st Acceptance Session)|5|5|   
|9 November (2nd Acceptance Sessions)|6|4|
|13 November |3|1|
|23 November (Final testing) (Remaining Bugs)|0|2|
![](https://github.com/harjot656/EMS/blob/master/Bugs_Tracking_Graph.PNG)

## Sample script (syntax) to run the unit tests on AWS.
**NOTE** For academic purpose all the test cases are/were running on AWS(pilot deployment platform)
* cd /cygdrive/c/Users/HarjotSingh/Desktop
* ssh -i "HarjotAwskey.pem" ec2-user@ec2-18-191-199-104.us-east-2.compute.amazonaws.com
* cd /var/www/html/employee-management
* vendor/bin/phpunit

After Running the above syntax on Cygwin64 Terminal (cmd line used for development) all the 17 test cases pass. The screen shot is shown below. 
![](https://github.com/harjot656/EMS/blob/master/Passing_test_Screenshot_17.png)
