### Network Traffic Analysis with Wireshark

Layers of OSI Model

1. What does “OSI” stand for?

It stands for Open System Interconnection.

***

2. List the 7 layers of the OSI model and what each one is responsible for.

a. Physical Layer - Physical connection between the devices

b. Data Link layer - Node-to-node delivery of the message. To make sure data transfer is error-free from one node to another, over the physical layer.

c. Network Layer - Transmission of data from one host to the other located in different networks. Also functions of the network layer are Routing and Logical Addressing.

d. Transport Layer - It transport provides services to the application layer and takes services from the network layer. Segments (Data in the Transport Layer) are responsible for the End to End Delivery of the complete message.

e. Session Layer - It is responsible for the establishment of connection, maintenance of sessions, and authentication, and also ensures security.

f. Presentation Layer - The data from the application layer is extracted here and manipulated as per the required format to transmit over the network. It also Encrypt and Decrypt data, along with compression.

g. Application Layer - Here it produce the data, which then has to be transferred over the network. This layer also serves as a window for the application services to access the network and for displaying the received information on screen.

***

3. Distinguish which layers are the “hardware layers”, and which layers are the “software layers”. What does that even mean?

Hardware Layers (Physical, Data link, Network, Session)  Software Layers (Transport, Presentation, Application). Hardware Layers are connections that are made from physical hardware devices and Software Layers connections are made within the software/networking side.


***

4. How can the OSI model be used in troubleshooting?

The OSI model can be used as a template as it gives an order how information is processed. So troubleshooting can start at the very top, which  will be the Physical layer then work it all the way until the problem is resolved.

***

WIRESHARK

1. What is Wireshark? 

Wireshark is a network analyzer tool that captures packets from a network connection.

***

2. What is a packet?

A packet is a small segment of a larger message of data sent over computer networks.

***

3. What 3 high-level things does Wireshark accomplish? How could these be used for nefarious purposes? For benevolent purposes?

It can capture entire streams of traffic (thousands of packets). It can filter live data and can also visualize entire conversations and network streams. Nefariously, it can be used by users looking to extract sensitive data for harmful use. It can also be used for good, as it can help locate harmful packets within a network. 