A geocoder is a tool that allows us to obtain latitude and longitude coordinates from an address. There are many different geocoders available to us through the **geopy** python library. As of this writing the geopy library is not installed on our development machine so you will need to run scripts that use this on your own personal machine. You can use the Google geocoding API directly but geopy is much simpler to use and is the recommended method of obtaining coordinates.

A module has already been written to perform most geocoding tasks you will need to perform for this project. It is located in **NetworkCameras/Discovery/Tools/Geocoding.py** Instructions for using that module are located in the header. If that module doesn't work for what you need, instructions for using geopy are outlined below.

### Install Library
The first thing you will need to do is install geopy:   
```
pip install geopy
```
### Obtaining an API Key
Many geocoders require the use of a key to ensure you are not making too many requests in a day.

### Using the Library
Geopy allows you to use many different geocoding APIs. You can experiment with different geocoders until you find one that gives you the most accurate results. I have found **GoogleV3** and **Nominatim** to be the most accurate but you may find different geocoders work better than others depending on how you search for a location. Each geocoder works slightly differently so you will have to look at the [geopy documentation](https://geopy.readthedocs.io/en/1.11.0/) to see how they are used. For the purposes of this wiki I will go through how to use the GoogleV3 geocoder.

First you will need to import geopy into any script you want to use it in:   
```
from geocoders.geopy import GoogleV3
```  
If you want to use a different geocoder you would replace "GoogleV3" with the name of another geocoder such as "Nominatim"

### Obtaining Results

### Relevant Resources
* [Geopy Documentation](https://geopy.readthedocs.io/en/1.11.0/)
* [Google API Documentation](https://developers.google.com/maps/documentation/geocoding/start#sample-request)