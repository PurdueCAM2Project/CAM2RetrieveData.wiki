**Introduction**

CAM2 has the cam2 database where the camera data is held. This database is shared between the development machine, and the production machine. So when the cam2 database in the development machine is altered, the cam2 database in the production machine needs to be updated, and this is done by migrating the database form the development machine to the production machine. This tutorial will demonstrate how to migrate the camera data from the development's cam2 database to the cam2 database in the production machine. 

**Accessing the production machine**

Before you start migrating the camera data, you must first have access to the camcam account on the production machine. First thing you need is the password for the camcam account. Ask your team leader, the CAM2 leader, or Dr. Lu for the password of the camcam account, if you don't already have it. When you have the password then ssh into the machine by typing in the following command:
```bash
ssh camcam@cam2.ecn.purdue.edu
```
Congratulations! Now you have access to the production machine.

***Backing up databases***

This is the last step before migrating, and the most important step of them all. We all make mistakes, so to be careful we must create a backup of the cam2 database on the production machine. After you ssh into the camcam account execute this command:
```bash
mysqldump -u root -p cam2 > backup.sql
```
This command creates a file called backup.sql.
If you need to revert the database to the backup.sql data then execute this command:
```bash
mysql -u root -p -D cam2 < backup.sql
```

***Migrating Camera Data***

To start, ssh into your account on the development machine. When you are in the development machine execute these 3 commands:
```bash
mysqldump -u root -p cam2 camera > camera.sql
```
```bash
mysqldump -u root -p cam2 non_ip_camera > non_ip_camera.sql
```
```bash
mysqldump -u root -p cam2 ip_camera > ip_camera.sql
```
These 3 commands create 3 .sql files that are tables in the cam2 database that represent the camera data. Now disconnect from the development machine and execute these 3 commands:
```bash
scp -P 23432 <username>@ee220cpc2.ecn.purdue.edu:camera.sql .
``` 
```bash
scp -P 23432 <username>@ee220cpc2.ecn.purdue.edu:ip_camera.sql .
``` 
```bash
scp -P 23432 <username>@ee220cpc2.ecn.purdue.edu:non_ip_camera.sql .
``` 
These commands lines will transfer the 3 .sql files from the development machine into your current directory in your own machine. Now we will transfer these 3 files to the camcam account on the production machine, by executing these commands:
```bash
scp camera.sql camcam@cam2.ecn.purdue.edu:~ 
```
```bash
scp ip_camera.sql camcam@cam2.ecn.purdue.edu:~ 
```
```bash
scp non_ip_camera.sql camcam@cam2.ecn.purdue.edu:~ 
```
Now these 3 .sql files are in the production machine and can finale be migrated into the production machine's cam2 database. Lastly execute these last 3 commands to finish the migrating of the camera data from the development machine into the production machine:
```bash
mysql -u root -p -D cam2 < camera.sql
```
```bash
mysql -u root -p -D cam2 < ip_camera.sql
```
```bash
mysql -u root -p -D cam2 < non_ip_camera.sql
```
Congrats! You have migrated the camera data.

***Check if the migration worked***

Check if the migration worked, and that it didn't break the cam2 cite. Log into the cam2 cite and search for new cameras that have been migrated to the production machine. After that check if the cite didn't break by searching for multiple cameras in different locations, and checking if the images are displayed correctly. If the cite doesn't work correctly after you have migrated the data, then simply backup the database by running the second command I described in the Backing up the database section.

  