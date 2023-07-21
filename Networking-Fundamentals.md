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

**2.IP address**

<img width="738" alt="image" src="https://github.com/PeerawatAltoTechCourse/network/assets/132571902/4c8d4a3c-9b37-4485-87ec-56d98ee67759">\

Internet Protocol address, is a numerical label assigned to each device connected to a computer network that uses the Internet Protocol for communication. 

IP addresses play a fundamental role in enabling devices to identify and communicate with each other on a network.

**Format**

<img width="436" alt="image" src="https://github.com/PeerawatAltoTechCourse/network/assets/132571902/338ae756-10c0-4cf0-9bf2-fb28b3e7cae3">

IP addresses are written in a dotted-decimal format, consisting of four sets of numbers separated by periods (dots). Each set contains a value from 0 to 255, representing an 8-bit binary number. For example, an IP address could be written as "192.168.1.1."

_IPv4_ (Internet Protocol version 4) and _IPv6_ (Internet Protocol version 6). 

- IPv4 addresses are 32-bit long and have a limited address space, allowing for approximately 4.3 billion unique addresses. 

- IPv6 addresses are 128-bit long and offer an astronomically larger address space, allowing for trillions of unique addresses.

_Public vs. Private IP Addresses_

- Public IP addresses are assigned to devices that are directly connected to the internet, allowing them to be reachable from any other device on the global internet. 

- Private IP addresses, on the other hand, are used within private networks (like your home or office network) to identify devices locally but are not directly accessible from the internet. 

- Routers handle the translation of private IP addresses to a single public IP address, a process known as **Network Address Translation (NAT)**.

<img width="481" alt="image" src="https://github.com/PeerawatAltoTechCourse/network/assets/132571902/aa90715f-2849-4f7c-a60d-18c840c1eae7">

<img width="473" alt="image" src="https://github.com/PeerawatAltoTechCourse/network/assets/132571902/aab765f6-2d6a-4e02-9d1d-36a5e4c039f6">

**3.Repeater**

<img width="438" alt="image" src="https://github.com/PeerawatAltoTechCourse/network/assets/132571902/9ce1e88a-45a1-4e2e-9fc2-4e97f1d256fd">


a repeater is a network device that serves a simple but crucial function: 

- it regenerates and retransmits signals received on one network segment to extend the reach of the network. 

- The primary purpose of a repeater is to boost the signal strength so that data can travel over longer distances without significant degradation.

_Signal Regeneration:_

- When data is transmitted over a network, it travels as electrical signals, light pulses (in fiber optic networks), or radio waves (in wireless networks). 

- As the signal travels across the transmission medium (such as a copper cable or an optical fiber), it gradually loses strength due to attenuation, which is the reduction in signal power over distance. 

- This weakening of the signal can lead to data loss and errors.

_Amplification and Retransmission:_

- A repeater detects the incoming signal, amplifies it to a higher power level, and then retransmits the boosted signal back into the network.

- By doing so, the repeater ensures that the signal remains strong and clear, allowing it to continue its journey across the network without data loss.

_Extending Network Distance:_

- The primary purpose of a repeater is to extend the maximum distance over which data can travel on a network. 

- In wired networks like Ethernet, the maximum cable length for a single segment is limited (e.g., 100 meters for most Ethernet standards).

- By strategically placing repeaters along the network, the total distance between devices can be extended beyond this limitation.

_Transparent Operation:_

- A repeater operates at the Physical Layer (Layer 1) of the OSI model and is transparent to the data being transmitted. 

- It does not interpret the data packets or have any knowledge of higher-layer protocols. It merely focuses on signal regeneration and retransmission.

_Limitations:_

- While repeaters are useful for extending network distances, they also have limitations. 

- They cannot address issues related to network congestion, collisions (in half-duplex networks), or other higher-level network problems. 

- Additionally, repeating a signal does not address the problem of signal latency, which can be a concern in large networks.

**4.HUB**

<img width="449" alt="image" src="https://github.com/PeerawatAltoTechCourse/network/assets/132571902/94068f52-0325-43ab-b67a-7719bd505335">

- Everybody will see each other data

- BEEN REPLACED WITH SWITCH

**6.Switch**

<img width="432" alt="image" src="https://github.com/PeerawatAltoTechCourse/network/assets/132571902/064543e6-4728-4103-ae4a-5f6d279b6351">

