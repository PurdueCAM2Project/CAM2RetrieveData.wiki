##Downgrading Packages on Server
Occasionally, some programs might be buggy or break some plugins after upgrading to newer versions. Here is how you will downgrade to the older version if needed. The server runs on Ubuntu, so here steps should apply to Ubuntu distributions. Here we're using the Firefox browser as an example.
  
####Step 1: Remove unwanted package
```
sudo apt-get purge firefox
```

####Step 2: Get a .deb file
Search online for a .deb file of the version that you need and download the package using
```
wget <package_url>
```
######example: 
```
wget https://sourceforge.net/projects/ubuntuzilla/files/mozilla/apt/pool/main/f/firefox-mozilla-build/firefox-mozilla-build_46.0.1-0ubuntu1_amd64.deb/download
```

####Step 3: Install new package
```
sudo dpkg -i <package_name>
```
######example:
```
sudo dpkg -i firefox-mozilla-build_46.0.1-0ubuntu1_amd64.deb
```

###Step 4: Remove .deb file 
You can remove the .deb file on your directory after you are done.
```
rm <.deb_file>
```