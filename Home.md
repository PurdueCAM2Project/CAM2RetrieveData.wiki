## First time here?
Once you're done reading this page check out the [Onboarding page](Onboarding) for everything you need to get started as a Cam2 developer.  You can also access this page via the sidebar on the right which is present on every wiki page.

## Introduction
This is the repository for the CAMCAM project at Purdue University.  CAMCAM, the Continuous Analysis of Many CAMeras, is a system for analyzing streaming data.  The project can be split into four major parts:
* Collecting and organizing cameras  
Many cameras which return streaming data are available for public viewing on the internet.  These cameras are heterogenous and often difficult to find and use.  So far we have collected roughly 50,000 cameras.
* Analysis Programs  
In order to extract useful information from the cameras we have collected, we need to write image processing programs to analyze them.  These programs measure parameters such as brightness, motion, and color.
* Cloud Analysis Platform  
Programs which process images from the cameras are executed on cloud instances.  A manager initializes the instances, connects to the cameras, and starts the programs.
* Website  
Anyone can submit programs to the Manager through our web application.  Here they can also select which cameras they want to analyze based on meta data about the cameras.

## Understanding Git and the Development Server

First if you don't have any experience with GitHub we recommend checking out [this tutorial](https://www.atlassian.com/git/tutorials/what-is-version-control).

//Insert Introduction to the dev machine and how it works with Git.

Cam2 is developed and hosted on machines running [Ubuntu 14.04 LTS](https://wiki.ubuntu.com/TrustyTahr/ReleaseNotes) and thus it is best to have access to this OS on your personal machine. If you are unfamiliar with Linux and Ubuntu try reading [this guide](https://linuxjourney.com)  If you already have Ubuntu or would prefer to use an SSH client on your machine to work, you can skip this section.

There are two ways you can access Ubuntu, through a virtual machine like Virtual Box or VMWare or by dual booting Ubuntu alongside your current OS.  Dual booting means that Ubuntu will be running natively on your machine's hardware and using it will likely be faster and smoother than using a virtual machine.  If you are running Windows 7 or 8, follow [this really straightforward guide](http://www.everydaylinuxuser.com/2014/05/install-ubuntu-1404-alongside-windows.html) to dual boot Ubuntu 14.04 and you will be up and running in no time.  This is the setup your author uses.  Mac OS X does not technically support booting Linux with Boot Camp but you can find a guide for how to do this [here](http://www.everydaylinuxuser.com/2014/05/install-ubuntu-1404-alongside-windows.html).

Your author has also used Virtual Box to run Ubuntu on Windows and it is fairly nice, although there are some steps you should take to make it as fast as possible.  You can follow [this guide](http://www.howtogeek.com/124796/the-htg-guide-to-speeding-up-your-virtual-machines/) from How-To Geek to get optimum performance.

Now that you understand what development server is and how it works, you need to setup an account on the development server. Time to set up your account.

1. [Development-Server-Account-Setup](Development-Server-Account-Setup)
2. [Navigating the Database](Navigating the Database)
