### Overview
This is a continuation of the New York Traffic Camera website dicussed in [Finding Websites to Parse](Finding Websites to Parse) we will go through an example of how to parse a website using the Google Maps API. We will discuss how to determine the best way to parse a site and the tools you will use. As we said before parsing websites is difficult, no website is coded by the same person using the same methods. You must be creative. The best way to learn is to do. 

### Step 1: Identifying a Parsing Method for a Site using the Google Maps API
If the site has not been added to the database we must now see how we can extract the data from the website using BeautifulSoup4(BS4) or Selenium. Many traffic camera websites use the Google Maps API you can tell if a website uses this if the map has the Google logo in the bottom left hand corner. The example below continues to use the [NYC traffic camera website](http://dotsignals.org/) used in the example above. 

![GoogleMapExample.png](https://github.com/luyunghsiang/NetworkCameras/blob/master/WikiImages/GoogleMapExample.png) 

If this is the case you should try and find the JSon or XML file associated with the cameras. This file is loaded in the background of the page load so to see it we will need to use the developer window in Chrome or Firefox (The below example uses Chrome). You can open the developer window by using the F12 key or by write clicking on a page element and selecting "Inspect Element". After opining the dev window go to the network tab and then select XHR tab. You may need to reload the page but you should see some files show up below the load timeline. 

![JSonExample.png](https://github.com/luyunghsiang/NetworkCameras/blob/master/WikiImages/JSonExample.png)

You can look through the files that show up and see which one contains the location data for the camera. The JSon file should also contain some sort of ID for each camera. Will have to use this ID to match the location information tot the camera data URL. Many websites use a pattern such as the camera ID appears somewhere in the URL of the image data. If this is not the case you will have to look for some other way to match the location data to the image data URL. For this website we can look at the image data URL and see if the camera ID in the JSon file follows a specific pattern. You notice that the image data URL (http://207.251.86.238/cctv693.jpg) has "cctv693" in it. Let's check and see if the number after "cctv" matches the ID given in the JSon file. We open the JSon file in our browser and look for the ID "693" using Ctrl+F. Unfortunately there doesn't seem to be a camera with the ID matching "693" so we cant use that to match the location data to the camera image. Next we look back at the original popup window and notice the URL has "cid=745" at the end. This might also be a camera ID. We search "745" the JSon file again and we see that it returns a camera this time as shown below.

![cam745.png](https://github.com/luyunghsiang/NetworkCameras/blob/master/WikiImages/cam745.png)

You may also notice the content field of the JSon file also matches the description of the image seen on the original popup window.

![cam745Compaison.png](https://github.com/luyunghsiang/NetworkCameras/blob/master/WikiImages/cam745Compaison.png)

We now know how we can match the JSon data to the image URL. We will now explore how to write a scrip to extract this data into a output file so it can be imported into the database. 

### Step 2: Parsing a Site that uses Google Maps API
Now we will begin writing a script to parse the JSon file and retrieve the website information. Before you start to write the script please review that [Coding Standards Page](https://github.com/luyunghsiang/NetworkCameras/wiki/Coding-Standards-and-Requirements) as we have a specific format that must be followed when submitting code. First you must fill out the header. Below is an example of a properly filled out header.
![1-FillOutHeader.png](https://github.com/luyunghsiang/NetworkCameras/blob/master/WikiImages/1-FillOutHeader.png)

Next you must import the modules you need. The modules below are a good to start with we can add more later if we find that we need to. We also define our main function we will give it a descriptive name in case we want to use it in another module later. We also should be sure to include the `if __name__=='main':` line.

![2-ImportLib.png](https://github.com/luyunghsiang/NetworkCameras/blob/master/WikiImages/2-ImportLib.png)

In order to make sure we get every camera imported we will use the JSon file as reference. We want to parse the JSon file and get all the camera info we can from the JSon file and then use that information to get the rest of the information for the camera. Below we define 2 URL's one of them is the URL to the JSon file we found earlier the other is the popup URL from the camera we know we will need this URL to match the camera ID to the camera image URL. We open up our output list file for writing and then write the header in the format specified by the addCamera.py file that we will use to add the cameras to the database. Next we use urllib2 to open the URL and download the JSon data and parse it using the json python module.

![3-SetupOutputReadData.png](https://github.com/luyunghsiang/NetworkCameras/blob/master/WikiImages/3-SetupOutputReadData.png)

When we look at the JSon file we notice it's first key is the 'markers' key and all the camera data is located inside this key. We navigate inside the 'markers' key and then iterate through every key inside. We parse the JSon data into 5 variables. We can print all 5 variables to check that we have correctly parsed the JSon file.  We now have all the information we need except for city, state, country, and snapshot_url. However for this website all the cameras exist in New York, NY so we know that city, state, and country are constant for all entries. We just need to find the snapshot_url. 

![4-LoadJSonKeysIntoVar.png](https://github.com/luyunghsiang/NetworkCameras/blob/master/WikiImages/4-LoadJSonKeysIntoVar.png)

To get the snapshot_url let's first try to parse the page defined as url in the code above. When we take a quick look at the page source for the popup window below we can easily identify the img tag. Notice the src field contains the URL to the webcam image. This tag will be easy to parse because it is the first occurrence of img.

![5-FindingImageTag.png](https://github.com/luyunghsiang/NetworkCameras/blob/master/WikiImages/5-FindingImageTag.png)  

This tag will be easy to find with beautiful soup so lets open up the page and find the first instance of the tag 'img'. In the for loop we add the code to download the source HTML of the camera image popup using the urllib2 module. We send the HTML data to Beautiful soup to parse it. Next we use soup.find() to find the first instance of the img tag in the page source next we print the tag so we can see if the correct img tag was retrieved.

![6-ReadImgBS4.png](https://github.com/luyunghsiang/NetworkCameras/blob/master/WikiImages/6-ReadImgBS4.png)

We run the code to check it and show the output is below. You can immediately notice the src field of the img tag is empty! What is going on? When we compare the other fields of the img tag we can see they match up but the src field contents is missing.

![7-srcCheck.png](https://github.com/luyunghsiang/NetworkCameras/blob/master/WikiImages/7-srcCheck.png)

This means that the src field of the img tag is populated by a JavaScript execution. When we downloaded the website source we simply got the base HTML source of the page which is fine under most scenarios. This website however, automatically refreshes the image every second or so using JavaScript. So when we download the page source without executing the JavaScript it doesn't populate the src field. We will get around this by using the PhantomJS browser mentioned above. PhantomJS will load the whole page in a headless browser environment allowing us to execute the JavaScript. We will add a few modules and notes (Highlighted below) to our code so that it can be better understood. 

![8-HeaderCorrections.png](https://github.com/luyunghsiang/NetworkCameras/blob/master/WikiImages/8-HeaderCorrections.png)

Now we have to make sure that the PhantomJS browser ([Download Here](http://phantomjs.org/download.html)) executable is located in the same directory as our script. We will add an if statement to our code to define the browser for Selenium as the PhantomJS or PhantomJS.exe (Windows) depending on the platform.system() variable from the platform module we imported above. 

![9-Platform.png](https://github.com/luyunghsiang/NetworkCameras/blob/master/WikiImages/9-Platform.png)

We use Selenium to load the webpage in PhantomJS and then we will extract the webpage data and send it to BeautifulSoup. We have basically replaced the urllib2 HTML read with a Selenium page load and then extracted the HTML source from that. 

![10-PageLoadCorrection.png](https://github.com/luyunghsiang/NetworkCameras/blob/master/WikiImages/10-PageLoadCorrection.png)

Now when we check our output we the image URL!

![11-CorrectOutput.png](https://github.com/luyunghsiang/NetworkCameras/blob/master/WikiImages/11-CorrectOutput.png)

Now that we have parsed the snapshot_url most of our work is done! We can write all our information to the output file and prepare to add it to the database! Finally we need to quickly check if the webcam is active. When the webcam is inactive the src="img/inactive" we check this with the re module. Just before we write the snapshot_url we trim the "?math=(Random Number)" from the end as it is 

![12-CheckCameraActive.png](https://github.com/luyunghsiang/NetworkCameras/blob/master/WikiImages/12-CheckCameraActive.png)

Now let's run the script and check our output file to see that it has correctly written the information.

![13-FinalOutput.png](https://github.com/luyunghsiang/NetworkCameras/blob/master/WikiImages/13-FinalOutput.png)

It looks great! You're Done! Congratulations you can parse cameras. This process will very widely but this is one example just to get you started! Now we are ready for the final step of the process, adding the cameras to the database!

Before you [add the cameras to the database](Adding-Cameras-to-the-Database) you may want to read through the [How to Use the Geocoder](How to Use the Geocoder) page for information on helper functions you may want to use in the future.
