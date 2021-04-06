## Reflection on Lab 10.2

Compared to the previous labs that I've done, I would argue that this was probably one of the more challenging ones. For me personally, the issue was setting up the routers so that the PCs can ping from one system to another. I'm glad that we initially broke out into separate rooms as I found it quite helpful and reassuring working with others that were somewhat confused/having a hard time with the project. The mistake that was really an easy fix was setting up the RIP to v2. When using the default RIP for the router, I simply wouldn't be able to ping any of the pcs from Router 1 to Router 2 and vice versa.

The fix to this was to first have it set up as Router(config)#. From there, type the command `router rip`. After that, I typed `version 2` which changed RIP to RIPv2.

## UPDATE [4/6/2021]

The reason why I had such a hard time setting up the RIP router was that I completed this Lab before Lab 10.1 which covered pretty much everything about configuring the network using RIP. Felt like an idiot for not realizing that but hey, at least I know now.