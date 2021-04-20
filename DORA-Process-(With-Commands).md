### Note: The commands being shown are Linux specific.

## How to release and renew your DHCP address.

* Open up terminal and type in `ifconfig`. This will show a decent amount of details in regards to your IP Address as well as the network you're connected to.

* Once done, you're gonna want to type `sudo dhclient -r`. This provides a major role when renewing a DCHP Address as it initially removes it. 

* You'll be asked to enter a password. Even though it won't show you typing anything visually, it's still getting recorded as an answer so just type in your password to approve it.

* Once done, type in `ifconfig`. There shouldn't be anything showing for ipv4 address.

* Type in `sudo dhclient` and that should assign you a new dhcp address.

Here's an example of how it should typically look like (refer to the Wireshark logs as that actually showed a change unlike terminal):

![deliverableorsmth](https://user-images.githubusercontent.com/70912131/115437562-ffd31000-a214-11eb-996d-fbd4519ba15e.png)

