### Network scanning with NMAP

***

1. What is a port? Describe it with an analogy that would help a family member understand.

 It's a virtual location where networking communication starts and ends. A quick analogy could be as if a port is a one lane race track with a start and finish line. The communication aspect is the car.

***

2. What does a port scanner send to a port to check the current status?

A port scanner sends a packet of data to check for the status.

***

3. When a port scanner sends a request to connect, what are the three possible responses? Describe them.

The first is Open/Accepted. The computer will ask if there is anything it can do. The second is Closed/Not listening. The computer will respond that the current port is unavailable. The third is filtered/blocked/dropped. The computer does not respond to the request.

***

4. What is the difference between TCP and UDP?

TCP stands for Transmission Control Protocol and UDP stands for User datagram Protocol. The differences between the two are TCP sends packets in order with error checking and verification, while UDP moves much faster than TCP without error checking. UDP is used mostly for Live streaming and Online-Gaming. 

***

List and describe the ports used for the following:

Telnet - Port 23. It acts as terminal which accepts any keystrokes from the keyboard, interpret them and display output on screen.

SSH - Port 22. It serves as a method for remote log in.

DNS - Port 53. Its used for communication between a DNS client and server.

SMTP - Port 587. This port is used for encrypted email transmissions. 

HTTP - Port 80. Used commonly for internet communication to send and receive unencrypted data.

HTTPS - Port 443. Same as HTTP but the data is secured.

RDP - Port 3389. It a Microsoft protocol that enables remote connections to other computers.

Ping - Ping uses the ICMP protocol which doesn't have ports. It is a tool used for quality measurements of a Internet connection.