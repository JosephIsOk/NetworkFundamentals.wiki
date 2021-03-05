## Reflection on the Lab:

As for every lab, I found it helpful actually doing this manually as it gave me more of an insight as to really how connections work between multiple PCs and switches. This lab also involved multiple routers which required more setting up to do but allowed me to visually see how one PC connected to one switch within a router can connect to another PC (connected to one switch within a router). This might not be an accurate example but the first thought that came to my mind was pinging a computer located in Starbucks (just a random example) from your home PC and vice versa.

The only aspect of the Lab in which I struggled would be grasping the concept of how Subnet Masking works. Despite the fact that we went over it several times in our previous lectures, I still had to go back just to get a clear grasp of it for this lab.

## Configuration Specifics of Classful Subnetting

When configuring classful subnetting, it's important to have an IP address, Subnet Mask, and a default gateway. Some IP Addresses are specifically reserved for loopback.

Example:
IP Address: 192.168.0.0 and 192.168.255.255 (/24) can't be used as they're the two IP addresses reserved for loopback.

## Network Classes

IP addresses are typically divided into classes. The most common of them are classes A, B, and C. Each of the address classes has a different default subnet mask. You can identify the class of an IP address by looking at its first octet. Following are the ranges of Class A, B, and C Internet addresses, each with an example address:

* Class A networks use a default subnet mask of 255.0.0.0 and have 0-127 as their first octet. The address 10.52.36.11 is a class A address. Its first octet is 10, which is between 1 and 126.

* Class B networks use a default subnet mask of 255.255.0.0 and have 128-191 as their first octet. The address 172.16.52.63 is a class B address. Its first octet is 172, which is between 128 and 191.

* Class C networks use a default subnet mask of 255.255.255.0 and have 192-223 as their first octet. The address 192.168.123.132 is a class C address. Its first octet is 192, which is between 192 and 223.

[SOURCE: [TCP/IP addressing and subnetting](https://docs.microsoft.com/en-us/troubleshoot/windows-client/networking/tcpip-addressing-and-subnetting)]

An example of classful subnetting (taken from the lab) would be:

"We have a network 192.168.1.0/24 that we wish to subnet.  Our requirements include

* 1 Subnet of 15 hosts (Foster)

* 1 Subnet of 30 hosts (Joyce)

* 1 Subnet of 25 hosts (Skiff)

* 1 Subnet of 2 hosts for a point to point link between Foster and Skiff

* 1 Subnet of 2 hosts for a point to point link between Joyce and Skiff halls"

## RIP

RIP (from my understanding) is used to advertise the networks behind a router. You don't need to have a netmask.

## Serial Connections

Serial communication is a technique used to send data bit by bit using a transmitter (sender) and receiver.

It can be done via a Simplex (Sender -> Receiver), a Full-Duplex (Sender -> Reciever and Receiver -> Sender), a Network, and a Half Duplex. These are all known as transmission modes.

* The Simplex method is a one-way communication technique. Only one client (either the sender or receiver is active at a time). If a sender transmits, the receiver can only accept. Radio and Television transmission are examples of simplex mode.

* For Half Duplex mode, both sender and receiver are active but not at a time, i.e. if a sender transmits, the receiver can accept but cannot send and vice versa. A good example is the internet. If a client (laptop) sends a request for a web page, the webserver processes the application and sends back the information.

* The Full-Duplex mode is widely used communication in the world. Here both sender and receiver can transmit and receive at the same time. An example is your smartphone.

## IOS Commands

The only ios command I messed around with a bit would be the `ip address` command but even then I somehow wasn't able to get it to work. Not entirely sure why but thinking back, it might've been due to the fact that the IP address I was trying to setup via command was already set previously (as in I already typed the IP address and subnet mask in the respective categories for each PC, Switch and Router within Packet tracer).

[SOURCE: [Serial Communication and How it works](https://www.codrey.com/embedded-systems/serial-communication-basics/)]

 

