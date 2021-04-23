Note: This was done using Xubuntu (so the commands I'm going to list are Linux specific).



## How to create an ad hoc HTTP server using python

* First thing to do is create a directory so that you can host the server within that directory

* Open up terminal and type in the command `mkdir (directory name)` and hit enter. Then type `cd (directory name)/` and hit enter.

* You can create a text file within the file by typing in `echo (text) > index.html`

* Use `ls` to confirm whether or not the directory exists.

Once the directory is set up and exists, we can then move on to opening up the webserver:

* Type in the command `python3 -m http.server`. The web server should be running once you enter that command in.

## How to add an arbitrary port to ufw so that external systems could connect to it

* To do this, just add the desired port you wish to add where I labelled it as (Port). Code example: `python3 -m http.server (Port)`.

## How to enable/disable ufw

* Enabling the ufw firewall is pretty simple. Just type the command `sudo ufw enable` and hit enter. The firewall should be enabled once you've done that.

* If you want to disable the firewall, just replace the "enable" with "disable" like so `sudo ufw disable`.

## What is so special about TCP/Port 1337?

* It's an infamous port that's related to "WASTE Encrypted File Sharing Program"
