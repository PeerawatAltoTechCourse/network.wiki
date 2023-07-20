**Network device**

Clip : https://www.youtube.com/@PracticalNetworking

Textbook : https://www.haio.ir/app/uploads/2022/02/Networking-Fundamentals-by-Crystal-Panek-z-lib.org_.pdf

1.Host

<img width="450" alt="image" src="https://github.com/PeerawatAltoTechCourse/network/assets/132571902/65ad359c-27ad-4e94-86eb-14d2bd6699f5">


In networking, a host can be any device connected to a network that has a unique network address, also known as an IP address. Hosts can include computers, servers, laptops, smartphones, tablets, printers, IoT devices, and any other network-enabled device capable of participating in communication on the network.

_Client and Server_

<img width="470" alt="image" src="https://github.com/PeerawatAltoTechCourse/network/assets/132571902/3fb7c683-39a9-40de-8900-170eb4333dc6">

![image](https://github.com/PeerawatAltoTechCourse/network/assets/132571902/9853af9e-9861-408e-9361-02097fbf5e61)

Client Sends a Request:

- The client, which could be a computer, smartphone, or any other network-enabled device, sends a request to the server. 

- This request is typically triggered when " a user interacts with an application" , website, or service that requires data from the server. 

Domain name resolution

If the client uses a domain name in the request (e.g., [www.example.com](http://www.example.com/)), it needs to resolve the domain name to an IP address. 

- This process is known as domain name resolution and is performed using "the Domain Name System (DNS)". 

- The client sends a DNS query to a DNS server, which then returns the corresponding IP address for the domain name. 

- This IP address is used to identify the server on the network.

Client Sends the Request to the Server:

- Once the client has obtained the server's IP address (or if it already had it), it encapsulates the request into packets and includes the destination IP address (the server's IP address) in the packet header.

Routing the Packets:

- The packets travel through the network infrastructure, such as routers and switches, to reach the server.

- These network devices use routing tables to determine the best path for the packets to follow, hopping from one device to another until they reach the server's network segment

Server Receives the Request:

- When the packets reach the server, the server's network interface card (NIC) examines the packets' destination IP address to determine if they are meant for that server.

Client Receives the Response:

- The response packets travel back through the network infrastructure, following a path similar to the one taken by the request packets, until they reach the client.

Client Processes the Response:

- Upon receiving the response, the client's network interface card examines the packets' destination IP address to verify that they are meant for the client.

- If the packets contain a valid response to the client's request, the client processes the data and, in the case of web browsing, displays the requested webpage in the browser.

This client-server interaction is the fundamental basis for most network communication. The client makes requests, and the server responds with the requested data or service. It is important to note that different network protocols (e.g., HTTP, FTP, SMTP) may be used depending on the type of service or data being requested and delivered. Understanding this client-server model is crucial for comprehending more complex networking concepts and designing efficient network architectures.

