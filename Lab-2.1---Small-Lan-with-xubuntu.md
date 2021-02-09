# whoami and sudo -i commands

* If you type in `whoami` followed by `sudo -i` you'll be provided with helpful information such as your IP address and MAC address.

# Changing passwords

To do this, type in `passwd` and hit enter. 

* Enter your old password

* Enter your new password twice

# Adding an administrative user

* Search for "users and groups"

* Click on the add button with the green plus sign

* Name your new user

* Type in the password for the new user.

* To make the user have admin control, click the change button next to account type. From there, you can make the user an administrator.

# Installing software

* In order to use net tools, you're gonna want to install it as for most OS, it's not pre-installed.

* To do this, simply type in and enter `sudo apt install net-tools -y`

# Pinging systems

* Typically, you'll get better results if you ping sequential addresses (ping 10.0.17.5 and so on.  10.0.17.51 is a good place to start too).

* To ping a system type in `ping -c1 (system address)` where (system address) is the IP address that you want to ping to.

# Displaying the arp cache

* Before you display the arp cache, make sure that you've pinged at least one server/ip.

* Once that's been done, type in `arp -a`. That should provide you with a list of info provided you've pinged an address prior to this command.