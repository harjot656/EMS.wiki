![Architecture_Diagram_Low_Level](https://github.com/harjot656/EMS/blob/master/Architecture_Diagram_LowLevel.png)

# Brief Description.
The system will be a web-based application. The system will be deployed & hosted on amazon web services (AWS). The system will firebase cloud-host database  as the back end database. 
The system will use PHP, HTML, CSS & JavaScript for developing a dynamic user interface of the application. Additionally, the system will Laravel framework for the web development. Laravel is a free, open-source PHP web framework used for the development of web applications and supports the model–view–controller architectural pattern. The system uses MVC pattern for development of the application. API Controllers (firebase_db_connect.php file) is located in \config\ whereas the views (UI files) are located in \resources\views\ . API controller wraps the interaction with Firebase and UI components (i.e. blade.php files). ems-php-7be99-008e26379391.json file (located in /vendor/ems-php-7be99-008e26379391.json/) has all the credentials & the key to authenticate the use to firebase console. Once the authentication is done the API to the database (firebase_db_connect.php) allows the other controllers to make calls to Firebase.


#### Some key view files.
* **add_attendance.blade.php** is a view file that enables the user to add attendance to the system.
* **attendance.blade.php** is the view file that displays the attendance of all the employees.
* **login.balde.php** is the view file that allows the user to input the credentials to access the system.
* **report_view.blade.php** is the view file that allows the user to make selection to create attendance report and create the report. The system than renders it to a fine .pdf format when ctrl+p (print is selected) and can be saved accordingly.

