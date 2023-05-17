### RADIUS Authentication 
1. Explain each of the three A’s as you would to a non-technical family member. Use an analogy or a story.

I would use a analogy to explain the three A's as the same when getting money from a bank. The first A (Authentication) is in place to make sure the person who wants access to the money will have to have a bank card, I.D. and would have to be on the account to have access. With the second A (Authorization, When a person goes to the bank they need to know if a person has access to a account. The third A (Accounting), where the bank keeps a record on who took money out, deposits and withdraws, etc.

***

2. What should the administrator do if the ACS server fails to authenticate a user during AAA implementation?

According to the read, if the ACS server was to ever fail the administrator should use a local database of the device as a backup, in the method list, to implement AAA.

***

3. What is the role of the NAS in the AAA implementation using an ACS server? Use a diagram.

According to the read the NAS sends authentication requests to the ACS server and the server takes the decision to allow the user to access the network resource.


***


RADIUS Concepts
1. What are the benefits of using RADIUS for authentication and authorization?

RADIUS can connect to a network through a network access server (NAS), in which NAS queries the authentication server to get authentication, authorization and configuration information about the remote user.

***

2. What is RADIUS and what does it stand for?

RADIUS (Remote Authentication Dial-In User Service) is a client-server protocol that enables remote access communicate with a central server to authenticate dial-in users.

***

3. Research: What encryption algorithms does RADIUS use?

According to the internet, The RADIUS protocol transmits obfuscated passwords using a shared secret and the MD5 hashing algorithm. MD5 ((Message Digest Algorithm 5) is a widely used cryptographic hash function that takes an input (message) and produces a fixed-size 128-bit (16-byte) hash value, typically represented as a 32-character hexadecimal number. Chat GPT explains "MD5 is considered to be a weak hashing algorithm from a security standpoint. Over time, significant vulnerabilities have been discovered, making it susceptible to collision attacks and pre-image attacks."

