This guide shows developers how to setup up their machine and access their account on the current development machine, ee220cpc2.ecn.purdue.edu.  This guide assumes that the following command has already been run for each new user on the development server:  
:information_source: Any time you see carrots with a word inside like `<username>` or `<full name>` this refers to **your** username or **your** full name!
```bash
sudo useradd -s /bin/bash -m -d /home/<username> -G camcam,sudo <username>
sudo passwd <username>
# enter "password" as the password #
```
### Installing Ubuntu
Cam2 is developed and hosted on machines running [Ubuntu 14.04 LTS](https://wiki.ubuntu.com/TrustyTahr/ReleaseNotes) and thus it is best to have access to this OS on your personal machine.  If you already have Ubuntu or would prefer to use an SSH client on your machine to work, you can skip this section.

There are two ways you can access Ubuntu, through a virtual machine like Virtual Box or VMWare or by dual booting Ubuntu alongside your current OS.  Dual booting means that Ubuntu will be running natively on your machine's hardware and using it will likely be faster and smoother than using a virtual machine.  If you are running Windows 7 or 8, follow [this really straightforward guide](http://www.everydaylinuxuser.com/2014/05/install-ubuntu-1404-alongside-windows.html) to dual boot Ubuntu 14.04 and you will be up and running in no time.  This is the setup your author uses.  Mac OS X does not technically support booting Linux with Boot Camp but you can find a guide for how to do this [here](http://www.everydaylinuxuser.com/2014/05/install-ubuntu-1404-alongside-windows.html).

Your author has also used Virtual Box to run Ubuntu on Windows and it is fairly nice, although there are some steps you should take to make it as fast as possible.  You can follow [this guide](http://www.howtogeek.com/124796/the-htg-guide-to-speeding-up-your-virtual-machines/) from How-To Geek to get optimum performance.

### Development Server Setup
Now that you are (hopefully) running Ubuntu, we will configure your account on the development server and setup some an ssh key to access Github and the Cam2 source code.

1. Log into the ee220 machine.  We will use ssh via a command line to do this.  When prompted for the password, enter "password".

 ```bash
 ssh <username>@ee220cpc2.ecn.purdue.edu -p 23432
 ```
2. Now, change your password using the `passwd` command.

 ```
 passwd <your username>
 ```
3. Configure your git account on the ee220 machine.  The quotes are important.

 ```
 git config --global user.name "<full name>"  
 git config --global user.email "<email associated with your github account>"
 git config --global push.default simple

 ```

4. In your home directory, create a .ssh directory.  This will be used to store your keys.

 ```
 mkdir .ssh
 ```
5. Change into your .ssh directory and create a github directory.

 ```
 cd .ssh
 mkdir github
 ```
6. Create and edit a config file for ssh.  Enter the text **exactly** as shown.
  * Create and open config file
   ```
   nano config
   ```
  * Enter this text:
   ```
   Host github
         User git
         Hostname github.com
         PreferredAuthentications publickey
         IdentityFile ~/.ssh/github/id_rsa
   ```
7. Now it's time to create the actual key.

 ```
 ssh-keygen -t rsa -C "<comment for the key like ee220>"
 ```

 Where it says "enter the file in which to save the key", type:  

 ```
 /home/<username>/.ssh/github/id_rsa
 ```
:bangbang: You must type exactly this, you cannot do something like `~/.ssh/github/id_rsa` as ssh-keygen does not register this properly for some reason.

  After you have specified where to save your key you will be prompted for a password.  It is up to you whether you want to protect your ssh key with a password but we recommend that you do not because it is a pain to enter the password every time you need to log into a remote machine.  To have no password, **press enter twice**.

8. Copy the key to github

 Open a web browser and navigate to github.com.  Click your avatar at the top right, and click "Settings" from the dropdown menu. To the left of the page in the list, click "SSH Keys" and in the top right click "Add SSH Key".  
 In your terminal, you will need to print out the contents of the key and paste these contents into the tab you opened above.

 ```
 cat github/id_rsa.pub
 ```

 Now click add key in github.
9. Test your key.

 If you have done everything correctly and you run the following command, you will see a message from github.

 ```
 ssh github
 ```

10. Troubleshooting.

  If you are unable to access Github or having other problems, check the directory structure and permissions of your .ssh directory with the `tree` command.  You should see this (the authorized_keys and known_hosts files are created automatically when you ssh into machines - you may or may not see them):

  ```
  ➜  ~ tree -p ~/.ssh
  .ssh
  ├── [-rw-r--r--]  authorized_keys
  ├── [-rw-r--r--]  config
  ├── [drwxrwxr-x]  github
  │   ├── [-rw-------]  id_rsa
  │   └── [-rw-r--r--]  id_rsa.pub
  └── [-rw-r--r--]  known_hosts
  
  1 directory, 5 files
  ```

### Get the Code
With Github access working, you can checkout the code.  In your home directory run the following command:

```
git clone -b development github:luyunghsiang/BigData.git
```

Troubleshooting:

```
    Cloning into 'BigData'...
    error: Malformed value for push.default: simple
    error: Must be one of nothing, matching, tracking or current.
    fatal: bad config file line 6 in /home/<username>/.gitconfig
```

If you receive the above error when trying to clone the repository use this command and then try to clone again.
```
git config --global push.default matching
```

There are several useful scripts that come with the repository.  You should be able to enter the `db` command and be placed into the database (quit by typing "\q").  You can also enter the `rds` command like so:

```
➜  ~  rds

Server running at 128.46.75.62:<port number>
Kill this server by pressing Ctrl C
```

You can go to `ee220cpc2.ecn.purdue.edu:<port number>` or `128.46.75.62:<port number>` in your browser and check out the Cam2 website.  Congrats!  You've got your own version of Cam2 running in your home directory.

### Add SSH Key to Personal Machine (Linux and Mac only)

In the previous sections, we created an ssh key to access Github from the development server.  Now we will create another one using a very similar process to access the development server from your personal machine.

4. In your home directory, create the .ssh directory.  This will be used to store your keys.

 ```
 mkdir .ssh
 ```
5. Change into your .ssh directory and create a `cpc2` directory (short for ee220cpc2.ecn.purdue.edu).  This will store your key to connect to the development server.

 ```
 cd .ssh
 mkdir cpc2
 ```
6. Create and edit a config file for ssh.  Enter the text exactly as shown.
  * Create and open config file
   ```
   nano config
   ```
  * Enter this text (my username for ee220 is 'epberry' for example):
   ```
   Host cpc2
         User <username for ee220>
         Hostname ee220cpc2.ecn.purdue.edu
         PreferredAuthentications publickey
         IdentityFile ~/.ssh/cpc2/id_rsa
   ```
7. Now it's time to create the actual key.

 ```
 ssh-keygen -t rsa -C "<comment for the key like ee220>"
 ```

 Where it says "enter the file in which to save the key", type:

 ```
 /home/<username>/.ssh/cpc2/id_rsa
 ```

 When prompted for the password, press enter twice.
8. Now we need to transfer the key to ee220cpc2.  This is the key step that is different.  It's basically a command line version of copying and pasting your key into Github's website.  If you have trouble with the following commands you can always just manually copy and paste your key into the authorized_keys file in the .ssh directory on the development server.
  * **For Linux** (You will need to enter your password for this)
   ```
   ssh-copy-id -i ~/.ssh/cpc2/id_rsa.pub <username>@ee220cpc2.ecn.purdue.edu
   ```
  * **For Mac**
   ```
   cat ~/.ssh/cpc2/id_rsa.pub | ssh <username>@ee220cpc2.ecn.purdue.edu "cat >> ~/.ssh/authorized_keys"
   ```

9. To test that this worked, the following command will let you log into the machine.

 ```
 ssh cpc2
 ```
10. You can log out by typing `exit`.  You should now have two keys, one from your machine to the development server, and one from the development server to github.  You can use the first one to log into the development server as in the step above and the second one will function behind the scenes when you do things like `git push` or `git pull`.
