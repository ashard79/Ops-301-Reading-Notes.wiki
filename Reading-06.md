### Network Address Translation

***

1. What is the main purpose for implementing NAT on a network?

It's the process of converting one or more local IP address thats translated into one or more Global IP address and vice versa in order to provide Internet access to the local hosts.

***

2. At what layer of the OSI model does NAT happen?

Network address translation is taking place within the network layer (Layer 3). within this layer, IP address are being remapped or translated.

***


3. What happens to packets when NAT runs out of addresses in the pool of available IPs?

The packets will be dropped and an Internet Control Message Protocol (ICMP) host unreachable packet to the destination is sent. 

***


4. What disadvantage does using NAT pose for routers?

Because the router is in the network layer, the use of NAT will cause it to tamper with the port numbers.