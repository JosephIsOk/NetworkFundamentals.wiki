# How to dump your arp cache in Linux

First thing is that you’ll have to become root on your system.

Once that’s done you run the following commands in sequence:

`arp –n`

This line allows you to view your ARP cache. It will let you know if it needs a refresh or not.

`ip –s –s neigh flush all`

This command is used to clear the ARP cache.

`arp –n`

By using this command again, you validate the results. You’ll also be able to compare the pre-clear list with the post-clear results and make better sense of what was wrong with your system.