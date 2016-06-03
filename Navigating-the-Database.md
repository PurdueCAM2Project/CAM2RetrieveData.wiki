Now that you have setup your development server account you need to be able to navigate the database. Understanding the database and it's structure is important. Although you won't be adding any cameras manually, you must be able to query the database to check if any cameras have been imported from a specific domain. Getting familiar with MySQL is important so we will review a few commands and give some examples.

To connect to the development database, ssh into your development server account and simply type "db" anywhere. You will always use the cam2 database on the develupment server so type "USE cam2;" to navigate to the cam2 database. Now that you are in the cam2 database we will go thorough a few examples of how to query the database. 

###Example 1:
First we need to understand the structure of the cam2 database. We can use the command "SHOW TABLES;" to show the tables on the database. Notice all MySQL commands end with a semi-colon.

![SHOWTABLES.png](https://github.com/luyunghsiang/NetworkCameras/blob/master/WikiImages/SHOWTABLES.png)

Each camera and all its information is stored in the "camera" table on the cam2 database. We can use the command "DESCRIBE camera;" to show all the column headers in the camera table.
'''+---------------------------+----------------------+------+-----+-------------------+-----------------------------+
| Field                     | Type                 | Null | Key | Default           | Extra                       |
+---------------------------+----------------------+------+-----+-------------------+-----------------------------+
| id                        | int(10) unsigned     | NO   | PRI | NULL              | auto_increment              |
| camera_key                | varchar(200)         | YES  | UNI | NULL              |                             |
| encrypted_camera_key      | varchar(200)         | YES  |     | NULL              |                             |
| type                      | varchar(10)          | YES  |     | NULL              |                             |
| source                    | varchar(20)          | YES  |     | NULL              |                             |
| latitude                  | float                | YES  |     | NULL              |                             |
| longitude                 | float                | YES  |     | NULL              |                             |
| country                   | varchar(50)          | NO   |     | NULL              |                             |
| state                     | varchar(30)          | YES  |     | NULL              |                             |
| city                      | varchar(30)          | YES  |     | NULL              |                             |
| resolution_width          | smallint(5) unsigned | YES  |     | NULL              |                             |
| resolution_height         | smallint(5) unsigned | YES  |     | NULL              |                             |
| frame_rate                | float(12,10)         | YES  |     | NULL              |                             |
| is_video                  | tinyint(1)           | YES  |     | NULL              |                             |
| is_active                 | tinyint(1)           | YES  |     | NULL              |                             |
| is_safe                   | tinyint(1)           | YES  |     | 0                 |                             |
| is_high_load              | tinyint(1)           | YES  |     | 0                 |                             |
| is_analysis_restricted    | tinyint(1)           | YES  |     | 0                 |                             |
| utc_offset                | int(11)              | YES  |     | NULL              |                             |
| timezone_id               | varchar(50)          | YES  |     | NULL              |                             |
| timezone_name             | varchar(100)         | YES  |     | NULL              |                             |
| local_snapshot            | varchar(20)          | YES  |     | NULL              |                             |
| local_snapshot_date       | datetime             | YES  |     | NULL              |                             |
| inactive_since            | datetime             | YES  |     | NULL              |                             |
| inactive_count            | tinyint(2)           | YES  |     | 0                 |                             |
| reference_logo            | varchar(20)          | YES  |     | NULL              |                             |
| reference_url             | varchar(250)         | YES  |     | NULL              |                             |
| last_updated              | timestamp            | NO   |     | CURRENT_TIMESTAMP | on update CURRENT_TIMESTAMP |
| multiple_cameras          | int(11)              | YES  |     | NULL              |                             |
| is_located                | int(11)              | YES  |     | NULL              |                             |
| weather_wind_speed        | int(11)              | YES  |     | NULL              |                             |
| weather_temperature_faren | int(11)              | YES  |     | NULL              |                             |
| weather_humidity          | int(11)              | YES  |     | NULL              |                             |
| weather_code              | int(11)              | YES  |     | NULL              |                             |
| shared_id                 | int(10) unsigned     | YES  |     | NULL              |                             |
| marked                    | tinyint(1)           | YES  |     | NULL              |                             |
| weather_code_name         | char(50)             | YES  |     | NULL              |                             |
| indoor_outdoor_user       | tinyint(1)           | YES  |     | NULL              |                             |
| indoor_outdoor_program    | tinyint(1)           | YES  |     | NULL              |                             |
| in_location               | enum('Y','N')        | NO   |     | Y                 |                             |
+---------------------------+----------------------+------+-----+-------------------+-----------------------------+''' 
