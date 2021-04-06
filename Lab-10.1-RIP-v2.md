## Quick Synapse of the Lab

For this Lab, we had to configure the network using RIP as opposed to static. If someone were to set up the network using RIP, routers will collect information about other routers and the network through RIP broadcasts.

## How to Configure RIPv2 on Cisco

* Step 1: Open Command Line Interface (CLI) for the desired router you'd like to configure

* Step 2: Press the enter key. Type in `enable` then enter again. The text should show `R2#`.

* Step 3: Type in `conf t` and hit enter. It should look like `R2(config)#`. Type in `router rip` and hit enter. The directory should look like `R2(config-router)#`.

* Step 4: In order to properly configure a router on CISCO using RIP, you're going to want to set it up through RIPv2. To do this, type in `version 2`. The pretext won't change but don't worry as it has in fact change. You can check by going to Config -> RIP. Next to the RIP Routing, it should show (v2).

* Step 5: Going back to CLI, to assign a network address to the router, type in `network (address)` with the (address) being whatever address you want to declare that should be advertised.

## Troubleshooting

If you ended up typing a wrong command on CLI which caused you to be in a different directory, just type in `exit` and you should be taken back to the initial point of CLI.

## Helpful Resource

I found this article to be quite helpful when it came to understanding the concept of RIP and RIPv2. [Click here!](https://upskilld.com/learn/rip-and-ripv2-the-routing-information-protocol/)