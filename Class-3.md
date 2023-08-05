Date : 5 Aug 2023

<img width="301" alt="image" src="https://github.com/PeerawatAltoTechCourse/network/assets/132571902/030ebdd3-1767-45fe-b982-3e664b1f45a7">

1.High level protocol

a. Simplex (not in IoT) : Simplex is a one-way communication mode where data can only flow in one direction. In this mode, one device can only send data, and the other device can only receive data. It does not allow for two-way communication, meaning there is no capability for the receiving device to send any data back to the transmitting device. Examples of simplex communication include television and radio broadcasting, where the data is sent from the broadcaster to the viewers or listeners, but the viewers or listeners cannot send data back.

b. **Half-duplex**: Half-duplex is a two-way communication mode that allows data transmission in both directions but not simultaneously. It means that devices can either transmit or receive data at a given time, but not both at the same time. When one device is sending data, the other device has to wait to receive, and vice versa. Walkie-talkies are an example of half-duplex communication, where users must press a button to talk and then release it to listen.

<img width="187" alt="image" src="https://github.com/PeerawatAltoTechCourse/network/assets/132571902/3f1fd483-1a15-49a2-80a0-ec35f22f1a11">
**Zigbee** is primarily used for creating wireless networks and enabling communication between various devices, often referred to as "smart" or "Internet of Things" (IoT) devices. Some common applications of Zigbee include home **automation**, industrial automation, smart lighting systems, smart meters, and wireless sensor networks. and Zigbee **must have gateway** 

**BACnet MSTP** 

<img width="292" alt="image" src="https://github.com/PeerawatAltoTechCourse/network/assets/132571902/ee1d886b-4385-464c-8061-6623f7c1bf55">

**BACnet MSTP** (Master-Slave/Token-Passing) is a communication protocol used in building automation and control systems. BACnet (Building Automation and Control Networks) is a standard communication protocol specifically designed for the automation of building control systems. MSTP is just one of the several data link layers available in BACnet.

BACnet MSTP is based on the token-passing communication method, where devices take turns to communicate by passing a token. Here's a brief explanation of BACnet MSTP:

1. **Master-Slave/Token-Passing (MSTP)**: In BACnet MSTP, devices are organized into a network with a single master device and multiple slave devices. The master device controls the communication on the network and facilitates the token-passing mechanism. The token is a special message that circulates within the network, granting the right to transmit data to the device that holds it. When a device receives the token, it has the opportunity to transmit data or pass the token to the next device.

2. **Data Link Layer**: MSTP operates at the data link layer (Layer 2) of the OSI model. It defines how data frames are transmitted over the physical medium and how devices access the network.

3. **RS-485 Physical Layer:** BACnet MSTP typically uses the RS-485 physical layer for communication. RS-485 allows for long-distance communication and supports multi-point networks, making it suitable for building automation systems where devices may be located throughout a facility.

4. **Building Automation and Control Networks**: BACnet MSTP is commonly used in building automation and control systems to enable communication between various devices, such as sensors, actuators, HVAC (Heating, Ventilation, and Air Conditioning) equipment, lighting controls, and other building systems. This facilitates centralized monitoring, control, and data exchange in large buildings or facilities.

5. **Interoperability**: BACnet MSTP adheres to the BACnet standard, which promotes interoperability between different manufacturers' devices. This means that BACnet MSTP devices from different vendors can work together in the same network and be managed by a common building management system (BMS).

Overall, BACnet MSTP is a widely used and reliable communication protocol for building automation systems, enabling efficient control, monitoring, and integration of various devices to optimize the performance of modern buildings and facilities.

**Modbus**

Modbus is a popular communication protocol used in industrial automation and process control systems. It comes in two main variants: Modbus RTU and Modbus ASCII. Both variants use a simple and efficient master-slave communication model and are often implemented over serial communication interfaces like RS-485 and RS-232.

1. Modbus RTU (Remote Terminal Unit): Modbus RTU is the most common variant of Modbus and is widely used in industrial settings. It is known for its compact binary representation, which makes it efficient for transmitting data over serial communication links. In the RTU format, data is represented in binary, and each byte is sent as an 8-bit binary value. It does not use any delimiters or character framing. The communication is typically half-duplex, meaning devices can either send or receive data at a time. Modbus RTU is popular due to its high-speed communication, making it suitable for time-critical applications.

<img width="263" alt="image" src="https://github.com/PeerawatAltoTechCourse/network/assets/132571902/6d4bbf0c-0d3a-48cc-a713-1200e0654c2a">

2.Modbus ASCII: Modbus ASCII is another variant of the Modbus protocol. Unlike Modbus RTU, Modbus ASCII represents data using ASCII characters, allowing for easy interpretation and debugging when monitoring communication traffic. In the ASCII format, each byte is represented by two ASCII characters (two hex digits). Special ASCII characters, such as the colon (:) and the carriage return (CR), are used as delimiters to indicate the start and end of messages. Modbus ASCII is not as commonly used as Modbus RTU due to its slower communication speed and larger message size (due to the ASCII representation).

**Modbus TCP/IP** is another variant of the Modbus protocol, but it uses TCP/IP (Transmission Control Protocol/Internet Protocol) as its underlying transport mechanism. Unlike Modbus RTU and Modbus ASCII, which are designed for serial communication, Modbus TCP/IP is intended for communication over Ethernet networks. It is widely used in industrial and automation applications, especially in modern systems where Ethernet connectivity is prevalent.

Here are the key characteristics of Modbus TCP/IP:

1. Ethernet Communication: Modbus TCP/IP operates over standard Ethernet networks, allowing for fast and reliable communication between devices. It uses TCP/IP to establish connections, ensuring data integrity and reliable data exchange.

2. Full-Duplex Communication: Modbus TCP/IP supports full-duplex communication, enabling simultaneous bi-directional data exchange between devices. This facilitates real-time control and monitoring of industrial processes.

3. Encapsulation: In Modbus TCP/IP, Modbus messages are encapsulated within TCP/IP packets. The Modbus data is carried as the payload of the TCP packet, allowing multiple Modbus requests and responses to be multiplexed over a single TCP connection.

4. Ports: Modbus TCP/IP uses port 502 by default for communication. Devices that support Modbus TCP/IP listen on this port for incoming communication.

5. Interoperability: Like other variants of Modbus, Modbus TCP/IP is designed for interoperability between different devices and systems. This means that devices from various manufacturers can communicate with each other, enabling a diverse and flexible industrial automation ecosystem.

6. Flexibility: Modbus TCP/IP allows for easy integration with existing Ethernet networks, making it suitable for both new installations and retrofitting older systems.

<img width="318" alt="image" src="https://github.com/PeerawatAltoTechCourse/network/assets/132571902/7859d1bf-cb36-499f-a6eb-c46280494f00">

<img width="289" alt="image" src="https://github.com/PeerawatAltoTechCourse/network/assets/132571902/b40cd7f5-e9ef-438b-8c0e-39b405808342">

<img width="273" alt="image" src="https://github.com/PeerawatAltoTechCourse/network/assets/132571902/4c15058d-197e-4c21-87de-bc83d9c012c1">

Node-RED, PLC (Programmable Logic Controller), and NI (National Instruments) Angara with Modbus are three different technologies with various strengths and use cases for building automation. Let's compare them based on their characteristics and typical applications:

1. Node-RED:
    - Node-RED is an open-source flow-based programming tool that allows users to create visual programming flows for IoT applications and automation tasks. It provides a user-friendly graphical interface for connecting devices, APIs, and online services.
    - Node-RED is highly versatile and can be used in various applications, including building automation, data acquisition, IoT integration, and home automation. It offers flexibility in integrating different protocols and devices.
2. PLC (Programmable Logic Controller):
    - PLC is a hardware device used for industrial control and automation. It is a rugged and reliable controller designed for real-time control of processes and machinery in industrial settings.
    - PLCs are widely used in building automation to control HVAC systems, lighting, security systems, elevators, and more. They offer robustness, deterministic control, and support for various industrial communication protocols.
3. NI Angara with Modbus:
    - NI Angara is a data acquisition and control system developed by National Instruments. It can interface with various sensors and devices, and it supports the Modbus protocol for communication.
    - NI Angara with Modbus is suitable for building automation applications that require data acquisition, control, and integration with Modbus-enabled devices.

Comparing them for building automation:

- Node-RED: Node-RED is a flexible choice for building automation because of its ability to integrate different devices and protocols, including Modbus. It can be used to create custom automation flows and integrate with various IoT devices and cloud services, making it suitable for diverse building automation projects.
- PLC: PLCs are widely used in industrial building automation due to their robustness, reliability, and real-time control capabilities. They are well-suited for applications that require deterministic control, such as critical HVAC and safety systems.
- NI Angara with Modbus: NI Angara with Modbus is a good choice for building automation projects that require data acquisition and control using the Modbus protocol. It offers integration with a range of sensors and devices, making it suitable for specific automation tasks.

Ultimately, the choice between Node-RED, PLC, and NI Angara with Modbus depends on the specific requirements of the building automation project, the complexity of the automation tasks, and the desired level of integration with different devices and protocols. Each technology has its strengths, and the best fit will vary based on the specific use case and project objectives.

Modbus, LoRaWAN, and DTU (Data Terminal Unit) are three distinct communication technologies with different characteristics and applications. Let's compare them based on their features and use cases:

1. Modbus:
    - Modbus is a widely used communication protocol primarily used in industrial automation and control systems. It is commonly used in SCADA (Supervisory Control and Data Acquisition) systems, PLCs (Programmable Logic Controllers), and other industrial devices.
    - Modbus operates over serial communication interfaces like RS-485 and RS-232 (Modbus RTU and Modbus ASCII) or over Ethernet (Modbus TCP/IP). It uses a master-slave communication model, where a master device requests data from and sends commands to slave devices.
    - Modbus is suitable for short-range communication within an industrial setting and is widely used for control and monitoring of processes and devices.
2. LoRaWAN:
    - LoRaWAN (Long Range Wide Area Network) is a wireless communication technology designed for long-range and low-power IoT applications. It is ideal for connecting devices over a wide area, covering several kilometers in range, with low power consumption.
    - LoRaWAN operates on unlicensed radio frequencies and uses a star-of-stars network topology. It employs a network architecture with gateways that connect the end-devices to a central network server, enabling long-range communication.
    - LoRaWAN is suitable for applications like smart city infrastructure, environmental monitoring, asset tracking, and agriculture, where long-range communication and low-power operation are critical.
3. DTU (Data Terminal Unit):
    - A Data Terminal Unit (DTU) is a generic term for a device that is used to convert data from one communication protocol to another. For example, a DTU can convert data from Modbus to TCP/IP or cellular communication, allowing legacy devices to connect to modern systems.
    - DTUs are commonly used in industrial settings where legacy devices or systems use older communication protocols that need to be integrated into modern communication networks.

Comparing them based on use cases:

- Modbus: Modbus is ideal for short-range communication within an industrial environment. It is suitable for connecting devices and controllers in an industrial automation system.
- LoRaWAN: LoRaWAN is ideal for long-range communication over wide areas, making it suitable for IoT applications that require connectivity across large geographic areas.
- DTU: DTUs are used to enable communication between legacy devices or systems using one protocol and modern systems using a different protocol. They are valuable in scenarios where integration and interoperability are required between old and new technologies.

In summary, Modbus is ideal for short-range industrial automation, LoRaWAN is suited for long-range IoT applications, and DTUs are used to bridge communication between different protocols in specific scenarios. The choice depends on the specific requirements and objectives of the application or project.

**Bluetooth**

<img width="292" alt="image" src="https://github.com/PeerawatAltoTechCourse/network/assets/132571902/355d81dd-3fe6-4bc2-a46e-e66f87651f27">

Bluetooth is a widely used wireless communication technology in the context of IoT (Internet of Things) devices. It plays a crucial role in enabling connectivity and data exchange between various IoT devices, providing seamless integration and enhancing user experience. Here are some key aspects of Bluetooth in IoT:

1. Low Energy Bluetooth (Bluetooth Low Energy - BLE): Bluetooth Low Energy (BLE) is a variant of Bluetooth that is specifically designed for low-power applications. BLE consumes significantly less energy compared to classic Bluetooth, making it ideal for battery-powered IoT devices, such as wearable devices, smart sensors, and beacons. It allows these devices to operate for extended periods without frequent battery replacements.
2. Device-to-Device Communication: Bluetooth enables direct device-to-device communication without the need for an intermediary network or access point. This feature makes it convenient for establishing quick and ad-hoc connections between IoT devices within close proximity.
3. Mesh Networking: Bluetooth Mesh is an extension of Bluetooth technology that allows for the creation of large-scale mesh networks. In a Bluetooth mesh network, devices can relay messages for each other, increasing coverage and range beyond the limitations of traditional point-to-point Bluetooth connections. This capability is useful in scenarios where multiple devices need to communicate over an extended area, such as in smart home automation.
4. Smartphone Integration: Bluetooth is commonly used for integrating IoT devices with smartphones and tablets. Through Bluetooth connections, users can control and monitor IoT devices using mobile apps, providing a user-friendly interface and enabling remote access.
5. Security: Bluetooth technology incorporates various security features, such as pairing, encryption, and authentication, to ensure secure data exchange between devices. These security measures help protect IoT devices from unauthorized access and data breaches.
6. Standardization: Bluetooth is a globally recognized and standardized communication technology, ensuring interoperability between different Bluetooth-enabled devices from various manufacturers. This standardization allows for a diverse ecosystem of IoT devices that can seamlessly work together.
7. Over-the-Air (OTA) Updates: Many IoT devices with Bluetooth connectivity can receive firmware updates and software patches over the air, enabling easy maintenance and ensuring devices remain up-to-date with the latest features and security improvements.

**Bluetooth vs Zigbee**

<img width="198" alt="image" src="https://github.com/PeerawatAltoTechCourse/network/assets/132571902/905cb5b3-ca33-4384-a232-a7f2bdcffccb">
Zigbee can be connected as mesh to have longer range

Bluetooth can send more data but in shorter range

2.4GHz is easier to get intterupted 

c. Full-duplex: Full-duplex is a two-way communication mode that allows data transmission in both directions simultaneously. In this mode, devices can transmit and receive data at the same time, enabling real-time and uninterrupted communication. Ethernet networks and most modern communication systems, like smartphones during a phone call, use full-duplex communication to enable smooth and efficient data exchange.

**Low level protocol**

1. Digital Input Protocol:
    - Digital inputs are used to read binary values (0 or 1) from sensors or devices. They are often used to detect the status of discrete signals, such as the presence or absence of an object, the state of a limit switch, or the status of a button.
    - Common low-level protocols for digital input include:
        - GPIO (General Purpose Input/Output): This is a general term for the hardware pins on a microcontroller or microprocessor that can be configured as input or output pins. Various communication protocols, such as I2C, SPI, or UART, can be used to interface with digital input devices.
        - Modbus: Modbus is a widely used communication protocol that can be used to read and write digital inputs and outputs from industrial devices and PLCs.
        - Profibus: A fieldbus communication protocol commonly used in industrial automation for transmitting digital input and output data.
2. Digital Output Protocol:
    - Digital outputs are used to control external devices or actuators by sending binary signals (0 or 1). They can switch ON/OFF devices such as motors, relays, solenoids, or indicators.
    - The low-level protocols used for digital output are often the same as those used for digital input, such as GPIO, Modbus, or Profibus.
3. Analog Input Protocol:
    - Analog inputs are used to measure continuous physical values, such as temperature, pressure, voltage, or current. They convert the analog signal into a digital value that can be processed by a controller or PLC.
    - Low-level protocols for analog input can vary depending on the interface used by the analog-to-digital converter (ADC). Some protocols include:
        - I2C: Often used with ADCs that have I2C interfaces.
        - SPI: Commonly used with SPI-based ADCs.
        - 4-20mA: An analog current loop standard used in industrial applications for analog input transmission.
4. Analog Output Protocol:
    - Analog outputs are used to control devices that require continuous varying signals, such as controlling motor speed or valve position.
    - Similar to analog input, the low-level protocols for analog output depend on the interface used by the digital-to-analog converter (DAC). Some common protocols are I2C, SPI, or 4-20mA for industrial applications.

**magnet contactor**

<img width="283" alt="image" src="https://github.com/PeerawatAltoTechCourse/network/assets/132571902/7afd0baf-a452-4473-af15-299d3e68eba7">

**Tuya platform**

1.Create Project (select all API)

<img width="751" alt="image" src="https://github.com/PeerawatAltoTechCourse/network/assets/132571902/03c02cf1-fb6f-456d-9629-bf7400e27aa2">

2.Add App device

<img width="755" alt="image" src="https://github.com/PeerawatAltoTechCourse/network/assets/132571902/8c320405-8bb6-4e2a-87a0-6bb78a8d84c4">
<img width="743" alt="image" src="https://github.com/PeerawatAltoTechCourse/network/assets/132571902/c801040b-228b-4f39-aaf3-ece5e0cbca14">

- let’s add device on tuya smart phone

- And dev on PC

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/1b992c51-8857-43d0-a361-d3b8fd10bd4a/Untitled.png)

**Milesight**

Key features and offerings of Milesight products include:

1. Network Cameras: Milesight offers a wide range of network cameras, including fixed dome cameras, bullet cameras, PTZ (Pan-Tilt-Zoom) cameras, fisheye cameras, and more. These cameras support various resolutions, from standard HD to ultra-high-definition (UHD) and beyond.
2. Video Compression: Milesight cameras utilize efficient video compression algorithms, such as H.265 and H.264, to reduce bandwidth and storage requirements while maintaining high-quality video streams.
3. AI-powered Features: Many of Milesight's cameras come with advanced AI-powered features, such as facial recognition, people counting, intrusion detection, and object detection, providing intelligent video analytics for security and business applications.
4. PoE (Power over Ethernet) Support: Milesight cameras often support PoE, allowing them to receive power and data over a single Ethernet cable, simplifying installation and reducing cabling costs.
5. ONVIF Compatibility: Milesight products are ONVIF compliant, ensuring interoperability with other third-party ONVIF-compatible devices and VMS platforms.
6. Cybersecurity: Milesight places a strong emphasis on cybersecurity, implementing advanced security features to protect against potential cyber threats, ensuring the safety and integrity of the video surveillance system.
7. Video Management Software (VMS): Milesight offers a comprehensive VMS solution that allows users to manage and monitor multiple cameras from a centralized interface, providing features like video playback, event management, and user access control.

**BACnet**

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/b34e32b6-30d9-4b22-85e6-26444e4f7e51/Untitled.png)

There’s the specific frequency at **923 MHz** for Thailand (legally)

you can set the frequency on **channel**

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/b64a2e10-1559-42dc-9217-92e237dffae3/Untitled.png)

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/70799c96-e66b-443f-88d7-aef6162b5ada/Untitled.png)

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/8e98fbda-39dd-4eec-9d35-88619f86b9b7/Untitled.png)

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/e21fd2e9-fb8e-4995-9888-3559e58a4b61/Untitled.png)

COV enable = send when condition triggered

**LoRaWAN** 

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/563d14ae-dbce-4e2d-9bb1-2af606c11c73/Untitled.png)

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/e1a91728-3fd1-4e6c-95c7-7273f5b3a63d/Untitled.png)

- long range
- send data every ten mins , so it’s not real time
- Half duplex , 2500 devices
- low power

Yabe

Devices connected with a specific wifi , so we need to change to that WIFI

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/d03dabd9-177f-4220-b1ee-aa891555dac0/Untitled.png)

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/1f4f64d1-60b5-451f-b90f-ae7769c85524/Untitled.png)

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/483ea2ff-b78c-4735-af8a-89434f3c0428/Untitled.png)

Add our LOCAL ENDPOINT that the IoT devices are connecting

wait till we find the device

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/6d0de027-a1f3-4f08-923b-89927529e783/Untitled.png)

**3000** is instant number of gateway (BACnet server on **milesight**)

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/a6bf4066-c9de-4af2-971b-e17f28770dcb/Untitled.png)

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/56dcb2e6-7274-4674-90ae-03699bf92ed7/Untitled.png)

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/443c2112-14a1-415e-ac96-d7214b55dbde/Untitled.png)

We subscribe the node to get value of 20 points in the node

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/ca88ac1d-4fd4-4b7b-a2b7-c25544fa9195/Untitled.png)

On program

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/09131970-7b78-4340-b200-6c53c3579fa0/Untitled.png)

X = collect from BACnet

Y = comparator

for mid / small building , we use Jace8000 (1 core , 4 GB) , NIangara

**Vykon**

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/ec84bf96-5d6d-47fb-801e-469f5c0287b9/Untitled.png)

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/50523b7d-2171-40b6-9a4a-336cdd3e5df4/Untitled.png)

**Modbus RTU/ASCII and Modbus TCP**

Modbus is one of the protocols for communication 

**IoT devices**

1. Controller (EasyIO)

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/f2114a83-5b97-4208-b3b9-91dbdac76d63/Untitled.png)

2.Remote IO

2.1 RTU 

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/da0c07f7-3193-4eb5-8c85-2a08e3c2c26b/Untitled.png)

2.1.1 Switch 

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/fc9f01ed-51a8-4bd7-9357-8cf2d52622b5/Untitled.png)

2.2 TCP

Connect to converter to device

32 device limited

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/e31f2742-8429-4be8-b77d-e3384083ab93/Untitled.png)

1. Modbus converter (RTU to TCP)

then we can connect to Ethernet LAN

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/69b1d47e-5128-498c-9282-511545573a15/Untitled.png)

**ON software**

1. **Controller**

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/59ddf1fd-1e4d-4331-a1f6-b7e0db122d72/Untitled.png)

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/7f797f36-0822-42eb-9601-624a4cb6e3c1/Untitled.png)

**2.1 RTU**

Modbus RTU is one of the variants of the Modbus communication protocol, designed for serial communication in industrial automation and process control systems. RTU stands for "Remote Terminal Unit." Modbus RTU is widely used in scenarios where devices need to communicate over serial interfaces like RS-485 or RS-232.

Key features of Modbus RTU:

1. Serial Communication: Modbus RTU is designed for half-duplex serial communication, where devices can either transmit or receive data at a given time. The protocol uses RS-485 or RS-232 as the physical layer for transmitting data between devices.
2. Binary Representation: Modbus RTU uses a compact binary representation for data transmission. Data is represented in 8-bit binary format, making it efficient for transmitting data over serial links.
3. Asynchronous Communication: Modbus RTU is an asynchronous protocol, meaning it does not rely on a continuous clock signal between devices. Instead, devices synchronize their communication based on start and stop bits in each data frame.
4. Master-Slave Communication: In Modbus RTU, one device acts as the "master" and initiates communication with other devices, which are "slaves." The master sends requests to read or write data to specific memory locations on the slaves, and the slaves respond accordingly.
5. Error Checking: Modbus RTU includes a cyclic redundancy check (CRC) in each data frame to detect errors during transmission. This helps ensure the integrity of the data transferred between devices.
6. Data Types: Modbus RTU supports various data types, including binary, integer, floating-point, and more. Data is represented in 16-bit or 32-bit formats, depending on the data type.
7. Real-Time Communication: Modbus RTU is designed for real-time communication, making it suitable for time-critical industrial applications, such as process control and monitoring.

Modbus RTU is a widely used and robust protocol for connecting devices in industrial automation systems. It is particularly popular in scenarios where wiring distances are relatively short, and devices need to communicate over serial links efficiently. The simple and efficient design of Modbus RTU has contributed to its continued use in various industrial applications worldwide.

**2.2 Modbus TCP**

Modbus TCP is one of the variants of the Modbus communication protocol, designed for communication over Ethernet networks. TCP stands for "Transmission Control Protocol," which is part of the TCP/IP suite of protocols commonly used in computer networks, including the Internet.

Key features of Modbus TCP:

1. Ethernet Communication: Modbus TCP operates over standard Ethernet networks, allowing for fast and reliable communication between devices. It uses TCP as its transport protocol for establishing connections and ensuring reliable data exchange.
2. Full-Duplex Communication: Modbus TCP supports full-duplex communication, enabling simultaneous bi-directional data exchange between devices. This facilitates real-time control and monitoring of industrial processes.
3. Data Encapsulation: In Modbus TCP, Modbus messages are encapsulated within TCP/IP packets. The Modbus data is carried as the payload of the TCP packet, allowing multiple Modbus requests and responses to be multiplexed over a single TCP connection.
4. Port Number: Modbus TCP typically uses port 502 for communication. Devices that support Modbus TCP listen on this port for incoming communication.
5. Master-Slave Communication: In Modbus TCP, one device acts as the "master" and initiates communication with other devices, which are "slaves." The master sends requests to read or write data to specific memory locations on the slaves, and the slaves respond accordingly.
6. Real-Time Communication: Modbus TCP is designed for real-time communication, making it suitable for time-critical industrial applications, such as process control and monitoring.
7. Interoperability: Modbus TCP adheres to the Modbus standard, promoting interoperability between devices from different manufacturers. This means that Modbus TCP devices from different vendors can work together in the same network and be managed by a common SCADA (Supervisory Control and Data Acquisition) system or other control software.

3.**Converter**

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/315b6c38-35c6-4849-9511-b40b4115402a/Untitled.png)

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/176f5ac8-af9f-4d3d-b945-504f7cf510db/Untitled.png)

1. UI (univeral input , both digi and analog)