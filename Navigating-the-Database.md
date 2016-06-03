Now that you have setup your development server account you need to be able to navigate the database. Understanding the database and it's structure is important. Although you won't be adding any cameras manually, you must be able to query the database to check if any cameras have been imported from a specific domain. Getting familiar with MySQL is important so we will review a few commands and give some examples.

To connect to the development database, ssh into your development server account and simply type "db" anywhere. You will always use the cam2 database on the develupment server so type "USE cam2;" to navigate to the cam2 database. Now that you are in the cam2 database we will go thorough a few examples of how to query the database. 

###Example 1:
First we need to understand the structure of the cam2 database. We can use the command "SHOW TABLES;" to show the tables on the database. Notice all MySQL commands end with a semi-colon.

![SHOWTABLES.png](https://github.com/luyunghsiang/NetworkCameras/blob/master/WikiImages/SHOWTABLES.png)

Each camera and all its information is stored in the "camera" table on the cam2 database. We can use the command "DESCRIBE camera;" to show all the column headers in the camera table.

![DESCRIBEcamera.png](https://github.com/luyunghsiang/NetworkCameras/blob/master/WikiImages/DESCRIBEcamera.png)

