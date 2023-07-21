(My Name : Peerawat Yontamuti , Nickname : Tent)

**Weekly Lecture : Class 1 , Intro to networking**

Taking This Class On :  https://www.facebook.com/altoaiotacademy

Infomations : Me , Classmates , Chat GPT



**1. Wireless Backhaul enables the connection between network nodes over wireless links**

![image](https://github.com/PeerawatAltoTechCourse/network/assets/132571902/a62ad99d-1c7a-46a0-a51e-3c603c912880)

_Wireless Backhaul_ 

- used to connect network nodes or base stations (such as cell towers, Wi-Fi access points, or other communication devices) together to create a network backbone.

-  It is commonly used in rural areas, remote locations

- wireless devices or equipment installed at the customer's location to connect to a service provider's network. 

_Wireless CPE (Customer Premises Equipment)_

- the wireless devices or equipment installed at the customer's location to connect to a service provider's network. 

_PPPoE (Point-to-Point Protocol over Ethernet)_

- a network protocol commonly used to establish and manage the connections between a customer's premises (usually a home or office) and an Internet Service Provider's (ISP) network. 

- PPPoE is often used in DSL (Digital Subscriber Line) and some fiber-optic broadband connections.

Wireless Backhaul, Wireless CPE, and Wireless Access Points (APs) work together to create a seamless wireless network infrastructure, providing internet connectivity to end-users. 



**2. 2.4 GHz vs 5 GHz WiFi**

![image](https://github.com/PeerawatAltoTechCourse/network/assets/132571902/5bd3681a-c412-4f14-b379-8db0500a131f)

![image](https://github.com/PeerawatAltoTechCourse/network/assets/132571902/6ec0438e-0d1d-4ef0-9d16-bc46ded0fcc7)


**3.Networking Infrastructure and Setup**

![image](https://github.com/PeerawatAltoTechCourse/network/assets/132571902/9d74d56d-2e27-45c9-8cd3-377efee26d80)

_Internet_

- This refers to the external connection provided by the Internet Service Provider (ISP), typically through a fiber optic connection.

- The ISP connects your local network to the internet.

_Fiber_ 

- Fiber refers to the fiber optic cable used for high-speed data transmission. 

- The ISP uses fiber to deliver the internet connection to your premises.

_ONU (Optical Network Unit)_

- The ONU is **a device** that converts the fiber optic signal from the ISP into an electrical signal that can be used by your local network.

- It serves as the interface between the fiber connection and your internal network.

_PPPoE (Point-to-Point Protocol over Ethernet)_

- PPPoE is a network protocol that allows the ONU to establish and manage the connection between your local network and the ISP's network.

- It is a commonly used protocol for broadband connections like DSL or fiber.

_IP address_

- This is an IP address assigned to your ONU. 

- It is used for management purposes, allowing you to access the ONU's configuration interface.

_DHCP Server_

- The DHCP (Dynamic Host Configuration Protocol) server is responsible for automatically assigning IP addresses and network configuration settings to devices on your local network. 

- When a device connects to the network, the DHCP server provides it with the necessary information, such as IP address, subnet mask, gateway, and DNS servers.

_VLAN (Virtual Local Area Network)_ 

- VLAN is a technology that allows you to create separate virtual networks within a physical network. 

- It is often used for security, segmentation, and management purposes. 

- In this setup, VLANs are likely used to segregate different parts of the network, such as guest Wi-Fi from the main network.

_4 SSIDs (Service Set Identifiers)_

- An SSID is the name of a Wi-Fi network that devices can connect to. 

- Having 4 SSIDs means that the Wi-Fi network is divided into four different networks with distinct names.

- Each SSID can be associated with a different VLAN, which means that the devices connecting to each SSID are isolated from devices on other SSIDs, providing network segmentation and security.

_Putting it all together , Step by step_

- The internet connection from the ISP is delivered via fiber to the ONU.

- The ONU establishes a PPPoE connection to the ISP's network, allowing your local network to access the internet.

- The DHCP server dynamically assigns IP addresses to devices on your local network, allowing them to communicate and access the internet through the ONU.

- VLANs are used to segment and manage different parts of the network, creating separate virtual networks for specific purposes.

- The 4 SSIDs are associated with the VLANs, providing separate Wi-Fi networks with different names and security settings.


**4.Networking Setup with Point-to-Multipoint Wireless Bridging, Power over Ethernet (PoE)**

![image](https://github.com/PeerawatAltoTechCourse/network/assets/132571902/12f09862-2dcb-4697-b4ea-b651b8b9b806)

_Point-to-Multipoint Extended Network_

- This refers to a wireless network configuration where one central "Master" wireless bridge communicates with multiple "Slave" wireless bridges.

- The Master bridge acts as a central hub, while the Slave bridges extend the network to various remote locations.

_PoE Adapter (Power over Ethernet Adapter)_

- A PoE adapter is used to provide both power and data connectivity to the connected devices through a single Ethernet cable.

- It allows devices like wireless bridges to receive power and data over the same cable, simplifying installation and reducing cable clutter.

_PoE (Power over Ethernet)_

- PoE is a technology that enables the delivery of electrical power along with data over standard Ethernet cables.

- It is commonly used to power devices such as wireless access points, IP cameras, and wireless bridges without the need for separate power cables.

_LAN (Local Area Network)_

- The LAN refers to the local network within a specific location, such as a building or a campus.

- In this setup, the LAN connects various devices, including the DVR and computers, allowing them to communicate with each other.

_Slave Wireless Bridge_

- The Slave wireless bridges are the remote devices that receive the wireless signal from the Master wireless bridge and extend the network to distant locations.

- They establish a wireless link with the Master bridge to transmit data back and forth.

_Maximum Transmit Range 2km_

- This statement indicates that the Slave wireless bridges can communicate with the Master wireless bridge up to a maximum distance of 2 kilometers (approximately 1.24 miles).

_Master Wireless Bridge_

- The Master wireless bridge acts as the central hub of the Point-to-Multipoint extended network. 

- It communicates with all the Slave wireless bridges within its range and forwards data between the LAN and the remote locations.

_DVR (Digital Video Recorder)_

- The DVR is a device used to record and store video footage from surveillance cameras. 

- In this setup, it connects to the LAN and can communicate with the computers.

_Computer_

- The computer is a general-purpose device that connects to the LAN, allowing users to access the network resources and services, including the DVR.



![image](https://github.com/PeerawatAltoTechCourse/network/assets/132571902/7af10cc2-f0a9-42d8-8a67-377f67cfe505)

**5.NATLAN**


![image](https://github.com/PeerawatAltoTechCourse/network/assets/132571902/b38ed717-0567-4f2d-854b-f523ecf90e5c)

- NATLAN stands for "Network Address Translation Local Area Network." 

- It refers to a local network where Network Address Translation (NAT) is used to translate private IP addresses used within the LAN into a single public IP address that is visible on the internet.


**6.ISP MODEM**

![image](https://github.com/PeerawatAltoTechCourse/network/assets/132571902/3541717f-23c1-4bb4-aa89-dff67e440468)

![image](https://github.com/PeerawatAltoTechCourse/network/assets/132571902/7baf5031-798e-4be6-be61-395b27a11120)

![image](https://github.com/PeerawatAltoTechCourse/network/assets/132571902/587011a1-4f0d-4c81-9e89-8bc9df88c4bc)

_Internet_

- The internet refers to the global network of interconnected computer networks that allows devices to access various online services and resources.

_ISP Modem_

- The ISP Modem is provided by the Internet Service Provider (ISP) and serves as the bridge between the ISP's network and your local network. 

- It converts the internet signal from the ISP into a format that your local network can use.

_Router_

- The Router is a networking device that connects to the ISP Modem and provides network connectivity to multiple devices within your local network. 

- It acts as a central hub for data traffic and manages the flow of data between the devices and the internet.

_Access Point_

- The Access Point is a wireless networking device that allows wireless-enabled devices (such as laptops, smart TVs, and mobile phones) to connect to the local network and access the internet wirelessly.

- It provides Wi-Fi connectivity and extends the network's coverage area.

_Laptop/Smart TV/Mobile Phone (DHCP)_

- These devices represent the various devices in your home or office that connect to the local network and access the internet.

- When they connect to the Access Point, they use DHCP (Dynamic Host Configuration Protocol) to automatically receive IP addresses and network configuration settings from the Router. 

- This allows them to communicate with other devices on the network and access the internet.

_Putting it all together_

- The Internet signal comes from the ISP and connects to the ISP Modem.

- The ISP Modem passes the internet signal to the Router, which acts as the gateway for your local network.

- The Router manages network traffic and provides IP addresses and other configuration settings to devices connected to it.

- The Access Point extends the network's reach by providing Wi-Fi connectivity to devices like laptops, smart TVs, and mobile phones.

- When a device (such as a laptop, smart TV, or mobile phone) connects to the Access Point, it uses DHCP to obtain the necessary network settings from the Router, allowing it to access the internet.


**7 . Four types of IP Address = Public / Static / Private / Dynamic**

![image](https://github.com/PeerawatAltoTechCourse/network/assets/132571902/0e373204-f164-48e8-a1e0-2ca0c0ff0e9a)

**8.Class of IP address**

![image](https://github.com/PeerawatAltoTechCourse/network/assets/132571902/7cef4118-fef9-4b57-a6b3-e5b13a6fa4df)

![image](https://github.com/PeerawatAltoTechCourse/network/assets/132571902/6f3cc1ea-358c-4a4a-81cb-d79cc3d2f28b)

![image](https://github.com/PeerawatAltoTechCourse/network/assets/132571902/8c8ed7dd-6845-4b40-8f0f-1c6b8ef89bbd)





