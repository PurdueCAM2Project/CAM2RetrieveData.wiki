### Introduction
Parsing cameras for the database is not an easy task. There are many things you have to consider when looking at a website and deciding how to parse it. There are 7 major pieces of information you want to pull from the website for each camera Latitude, Longitude, City, State (USA Only), County, Snapshot URL, and Description. To get this information we will need to take advantage of several tools. The most important tool we use is Python if you are unfamiliar with python you should take some time to get used to the syntax. One easy way to learn the syntax is to read through the [python documentation](https://www.python.org/doc/) or you can use a tutorial such as [Codecadamy](https://www.codecademy.com/). The next tools that you should familiarize yourself with are [BeautifulSoup](https://www.crummy.com/software/BeautifulSoup/bs4/doc/) and [Selenium](http://www.seleniumhq.org/docs/01_introducing_selenium.jsp) both are Python modules that allow you to access and manipulate webpages based on the source HTML. The main difference between BeautifulSoup and Selenimum is that BeautifulSoup is headless meaning that it simply loads the page source rather than fully rendering the website in a browser like selenium does. BeautifulSoup is much faster if the website only contains static elements (not Javascript) otherwise it is best to use selenium. If you with to run a full featured headless browser environment you may also consider running [PhantomJS](http://phantomjs.org/) which works well with BeautifulSoup. Finally if you are unfamiliar with Bash, HTML, CSS, and JavaScript it is recommended that you become vaguely familiar with their structure and syntax.

### Setting Up Your Environment
[Here](https://github.com/luyunghsiang/NetworkCameras/blob/master/WikiImages/user_setup.bash) is an Ubuntu bash file that will setup all the packages you need to get started this will install:
* Python
* Libxml (XML/HTML parser)
* PIP (Python package manager)
* GitHub (Should already be installed)
* Beautiful Soup 4
* Selenium

### Overview
Next we will go through some examples of how to parse websites using some of the methods you will find. We will discuss how to determine the best way to parse a site and the tools you will use. As we said before parsing websites is difficult, no website is coded by the same person using the same methods. You must be creative. The best way to learn is to do. 

#### Step 1: Finding Cameras
The first step is finding a website to parse by searching for web cameras using Google. Once you find a website that has a substantial amount of cameras on it, you should check that the webcam stream is published in a way that we can interpret. The camera must be a stream of images, a collection of JPEG (or another static image format) images published to a specific URL and updated intermittently. You must be able to isolate the URL on which the image is published. You should look over the website and see if they have any copyright claim on the images and what the site's fair use policy is. To isolate the image data URL go to the page on the site that shows the newest image from the webcam. The example below is taken from the [NYC traffic camera website](http://dotsignals.org/). When we click on a camera on the map a popup window appears.

![NYCDOTExample.png](https://github.com/luyunghsiang/NetworkCameras/blob/master/WikiImages/NYCDOTExample.png)

This is not the actual URL that the image is published on because there is text on the page (Highlighted in red). This is not the URL that we want. To find the link to the image data we need to view the page source. Try using Ctrl+Shift+I or F12 to open the developer window in Chrome or Firefox. We want to find the image tag in the page HTML so we look for the img tag.

![FindImg.png](https://github.com/luyunghsiang/NetworkCameras/blob/master/WikiImages/FindImg.png) 

Now navigating to the src URL (http://207.251.86.238/cctv693.jpg) we find the address to the image data. The number on the end of the URL doesn't appear to be needed to access the image. Make sure to refresh the image and see that it changes to rarefy that the URL doesn't change with time. 

Before moving on you should also make sure there is a good description of the image and its location. If the site has a map of cameras plotted using the Google maps API then likely the location information is contained in a JSon file. We will discuss methods for extracting the location information in Part 3. 

#### Step 2: Check the Database
Now that you have checked the site satisfies all the above conditions, you should check the database to make sure that the site is not already indexed. To do this refer to the [Navigating the Database](Navigating the Database) page. 

#### Step 3: Identifying a Parsing Method for a Site using the Google Maps API
If the site has not been added to the database we must now see how we can extract the data from the website using BeautifulSoup4(BS4) or Selenium. Many traffic camera websites use the Google Maps API you can tell if a website uses this if the map has the Google logo in the bottom left hand corner. The example below continues to use the [NYC traffic camera website](http://dotsignals.org/) used in the example above. 

![GoogleMapExample.png](https://github.com/luyunghsiang/NetworkCameras/blob/master/WikiImages/GoogleMapExample.png) 

If this is the case you should try and find the JSon or XML file associated with the cameras. This file is loaded in the background of the page load so to see it we will need to use the developer window in Chrome or Firefox (The below example uses Chrome). You can open the developer window by using the F12 key or by write clicking on a page element and selecting "Inspect Element". After opining the dev window go to the network tab and then select XHR tab. You may need to reload the page but you should see some files show up below the load timeline. 

![JSonExample.png](https://github.com/luyunghsiang/NetworkCameras/blob/master/WikiImages/JSonExample.png)

You can look through the files that show up and see which one contains the location data for the camera. The JSon file should also contain some sort of ID for each camera. Will have to use this ID to match the location information tot the camera data URL. Many websites use a pattern such as the camera ID appears somewhere in the URL of the image data. If this is not the case you will have to look for some other way to match the location data to the image data URL. For this website we can look at the image data URL and see if the camera ID in the JSon file follows a specific pattern. You notice that the image data URL (http://207.251.86.238/cctv693.jpg) has "cctv693" in it. Let's check and see if the number after "cctv" matches the ID given in the JSon file. We open the JSon file in our browser and look for the ID "693" using Ctrl+F. Unfortunately there doesn't seem to be a camera with the ID matching "693" so we cant use that to match the location data to the camera image. Next we look back at the original popup window and notice the URL has "cid=745" at the end. This might also be a camera ID. We search "745" the JSon file again and we see that it returns a camera this time as shown below.

![cam745.png](https://github.com/luyunghsiang/NetworkCameras/blob/master/WikiImages/cam745.png)

You may also notice the content field of the JSon file also matches the description of the image seen on the original popup window.

![cam745Compaison.png](https://github.com/luyunghsiang/NetworkCameras/blob/master/WikiImages/cam745Compaison.png)

We now know how we can match the JSon data to the image URL. We will now explore how to write a scrip to extract this data into a output file so it can be imported into the database. 

### Step 5: Parsing a Site that uses Google Maps API