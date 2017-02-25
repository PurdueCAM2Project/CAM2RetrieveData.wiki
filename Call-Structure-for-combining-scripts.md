![Iteration 1.png](https://github.com/luyunghsiang/NetworkCameras/blob/master/WikiImages/Combining scripts/Iteration 1.png)

##Problem Statement:

Multiple programs are currently used to retrieve data from given camera(s) and store it in certain formats. These singleton programs are namely: archiver.py, archiver_url.py and StreamDownloader.py.

##Aim:

To combine multiple data retrieval programs that gather camera data. Creating a wrapper function to encapsulate these singleton programs would make data retrieval much more easier for the end user.

##Solution:

Our proposed solution is to create a single merging program that handles all required inputs and stores output according to user’s choice. This wrapper function would be able to handle any input given by the user and use a suitable data retrieval program. 
 	
We decided to use an CSV file with a well defined name and columns in the file for taking inputs from the user. The CSV file should be in the same directory as the wrapper and if it is not present we provide an option to the user to create this file for him (with the specified columns). The column data of this CSV file would allow the wrapper function to choose the necessary data retrieval program for any given operation, thus providing ease of use. Refer to the description header of each data retrieval program to understand the functionality of each program.

##Temporary Planned Layout of CSV file:-
 
![temporary_CSV_filelayout.JPG](https://github.com/luyunghsiang/NetworkCameras/blob/master/WikiImages/Combining scripts/temporary_CSV_filelayout.JPG) 