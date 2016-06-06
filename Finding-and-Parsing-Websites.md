### Introduction
Parsing cameras for the database is not an easy task. There are many things you have to consider when looking at a website and deciding how to parse it. There are 7 major pieces of information you want to pull from the website for each camera Latitude, Longitude, City, State (USA Only), County, Snapshot URL, and Description. To get this information we will need to take advantage of several tools. The most important tool we use is Python if you are unfamiliar with python you should take some time to get used to the syntax. One easy way to learn the syntax is to read through the [python documentation](https://www.python.org/doc/) or you can use a tutorial such as [Codecadamy](https://www.codecademy.com/). The next tools that you should familiarize yourself with are [BeautifulSoup](https://www.crummy.com/software/BeautifulSoup/bs4/doc/) and [Selenium](http://www.seleniumhq.org/docs/01_introducing_selenium.jsp) both are Python modules that allow you to access and manipulate webpages based on the source HTML. The main difference between BeautifulSoup and Selenimum is that BeautifulSoup is headless meaning that it simply loads the page source rather than fully rendering the website in a browser like selenium does. BeautifulSoup is much faster if the website only contains static elements (not Javascript) otherwise it is best to use selenium. If you with to run a full featured headless browser environment you may also consider running [PhantomJS](http://phantomjs.org/) which works well with BeautifulSoup. Finally if you are unfamiliar with Bash, HTML, CSS, and JavaScript it is recommended that you become vaguely familiar with their structure and syntax.

### Setting Up Your Environment
[Here](https://github.com/luyunghsiang/NetworkCameras/blob/master/WikiImages/user_setup.bash) is a bash file that will setup all the packages you need to get started this will install:
* Python
* Libxml (XML/HTML parser)
* PIP (Python package manager)
* GitHub (Should already be installed)
* Beautiful Soup 4
* Selenium


