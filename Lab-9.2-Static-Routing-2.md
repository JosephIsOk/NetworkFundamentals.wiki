## Configuring Static Routes

### Step 1:

Command: `configure terminal`

This command helps to enter into the configuration mode.


### Step 2:

Command: `ip route`

What this command does is that it configures the static route and also the interface for that static route. A helpful tip (that I recently learned about while browsing the internet) is to type `?` to show a list of the supported interface. You can also configure a next hop address. Then the preference value will set the administrative distance ranges from 1 to 255. Here the default is 1.

## Displaying Static Routes

Command: `show ip static route`

This command displays the information about a static route.

## Reflection on Static Routing Lab

I felt like while doing the lab, it was one of those assignments that looks a bit intimidating at first but once you get down to it, it's easier than you think (Lab 9.1 helped me out quite a bit in terms of understanding how Routing works in general). 

One thing that I did realize though is that if a system required a person to set up every new device by adding it to the network, that that would be both tedious, difficult, and inefficient. The reason why is because eventually you're going to be dealing and setting up so many devices with different static routes and RIPs that it'll just seem too much for the person assigned to set things up and get things working for every device.




