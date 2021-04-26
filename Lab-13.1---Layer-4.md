## Commands for Terminal on Linux

* You can get the IP address being used for a specific domain by pinging it. To ping a domain, type the command `ping (domain link)`.

* By typing `netstat -tupan`, you can get details about the connections your PC is making as well as some extra details. Here's an image to give you an idea of what to expect when typing the command:

![okadok](https://user-images.githubusercontent.com/70912131/116137848-c3078d00-a6dc-11eb-92c8-89826bb602df.PNG)

* You can filter the results by typing `netstat -tupan | grep (specific foreign address/port)`. This is helpful when you're dealing with a lot of connections.

## Commands for Wireshark

If you're dealing with a crap ton of logs and you want to get details about a specific port, in the search bar type in `tcp.srcport==(PORT)`. This definitely something you shouldn't forget on as you probably have to deal with lots of logs whenever using Wireshark.

