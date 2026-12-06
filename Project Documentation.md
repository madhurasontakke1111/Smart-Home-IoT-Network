# SMART HOME IOT NETWORK
### Computer Networks Project Documentation

**Simulation Tool:** Cisco Packet Tracer  
**Project Domain:** Computer Networks and Internet of Things (IoT)  


---

## 1. Introduction

The Internet of Things (IoT) is a technology that enables physical devices to communicate and exchange data over a network. Smart home systems use IoT technology to automate household activities, monitor environmental conditions, and control electronic appliances remotely.

This project focuses on designing and implementing a Smart Home IoT Network using Cisco Packet Tracer. The network connects multiple smart appliances and user devices through a wireless home network and establishes communication with a remote IoT registration server through a simulated WAN infrastructure.

The system enables users to monitor and control connected appliances through a centralized web-based IoT dashboard.

The project demonstrates the practical implementation of networking concepts such as wireless communication, DHCP, IP addressing, WAN routing, DNS, network security, and IoT device integration.

## 2. Problem Statement

Modern smart home environments contain several connected devices, including environmental sensors, automated climate systems, lighting systems, and electronic access controls.

Managing these devices efficiently introduces challenges related to network connectivity, security, addressing, and remote accessibility.

The project addresses the following problems:

**1. Lack of Centralized Remote Management**

Without a centralized IoT registration server, smart appliances may remain accessible only through local connections, limiting remote monitoring and control.

**2. Wireless Network Security**

Connecting smart devices through unsecured wireless networks can expose the home network to unauthorized access. Secure authentication and wireless encryption are necessary to protect connected devices.

**3. IP Addressing and Routing**

Multiple smart appliances require reliable IP configuration and communication across different network segments. Improper addressing and routing can prevent devices from communicating with remote servers.

## 3. Project Objectives

- To design and simulate a Smart Home IoT network using Cisco Packet Tracer.
- To establish wireless connectivity between multiple smart home devices.
- To implement DHCP for automatic IP address allocation.
- To configure WAN routing between the home network and remote server network.
- To implement WPA2-Personal security for wireless communication.
- To integrate a remote IoT registration server.
- To enable centralized monitoring and remote control of smart appliances.
- To verify end-to-end connectivity between the home network and remote IoT server.

## 4. Tools and Technologies Used

| Technology / Tool | Purpose |
|---|---|
| Cisco Packet Tracer | Network design and simulation |
| Internet of Things (IoT) | Connecting and managing smart devices |
| DHCP | Automatic IP address allocation |
| WAN Routing | Communication between different networks |
| DNS | Name resolution |
| WPA2-Personal (AES) | Wireless network security |
| Wireless Networking | Connecting smart home appliances |
| IoT Registration Server | Centralized device management |

## 5. Network Architecture

The proposed network consists of two major sections:

### 5.1 Home Network

The home network contains a wireless router that acts as the local gateway, wireless access point, and DHCP server.

It connects the following devices:

- Desktop PC
- Wireless Laptop
- Smartphone
- Smart Air Conditioner
- Smart Fan
- Smart Door
- Garage Door
- Smart Lamp
- Humidity Meter

The smart appliances and wireless clients connect to the home router through Wi-Fi, while the desktop PC uses a wired Ethernet connection.

### 5.2 Remote IoT Server Network

The remote server network consists of:

- Cisco 2901 Internet Router
- Cisco 2960 Ethernet Switch
- Remote IoT Server

The core router provides Layer 3 routing between the home network and the remote server subnet.

The Ethernet switch connects the router to the IoT server.

The remote IoT server hosts the IoT Registration Service, which allows connected smart devices to register and communicate with a centralized management dashboard.

### 5.3 Network Communication Flow

The overall communication path is:

**Home IoT Devices → Home Wireless Router → Core Internet Router → Ethernet Switch → Remote IoT Server**

The remote server handles device registration and management requests. Authorized users can access the dashboard through a web browser to monitor and control connected appliances.

## 6. Network Devices and Their Functions

### 6.1 Home Wireless Router

**Role:** Local Gateway, Wireless Access Point, and DHCP Server.

The home wireless router provides connectivity to all local devices and smart appliances.

Its main functions include:

- Broadcasting multiple wireless SSIDs.
- Providing WPA2-Personal wireless security.
- Assigning dynamic IP addresses through DHCP.
- Connecting the local home network to the WAN.
- Forwarding traffic toward the remote IoT server.

### 6.2 Core Internet Router

**Role:** Layer 3 WAN Transit Router.

The Cisco 2901 router provides communication between the home router and the remote server network.

It uses two Gigabit Ethernet interfaces:

- GigabitEthernet 0/0 connects to the home router WAN.
- GigabitEthernet 0/1 connects to the remote server network.

It performs IP packet forwarding between the two connected subnets.

### 6.3 Ethernet Switch

**Role:** Layer 2 Network Aggregation.

The Cisco 2960 switch connects the core router to the remote IoT server.

It forwards Ethernet frames between connected devices within the same local network.

### 6.4 Remote IoT Server

**Role:** Centralized IoT Management and DNS Server.

The remote server hosts the Packet Tracer IoT Registration Service.

Its responsibilities include:

- Registering smart home devices.
- Authenticating device connections.
- Maintaining device communication sessions.
- Providing a centralized web dashboard.
- Supporting remote monitoring and control.

### 6.5 End-User Devices

**Desktop PC:** Connected through Ethernet and used for initial network administration, configuration, and troubleshooting.

**Laptop:** Connected wirelessly and used for accessing the IoT management dashboard.

**Smartphone:** Connected through the guest wireless network and used to demonstrate remote access to the IoT dashboard.

## 7. Smart Home IoT Devices

The project integrates six smart home endpoints.

| IoT Device | Function |
|---|---|
| Air Conditioner | Remote ON/OFF control |
| Smart Fan | OFF, LOW, and HIGH speed control |
| Smart Door | Remote locking and unlocking |
| Garage Door | Remote opening and closing |
| Smart Lamp | OFF, DIM, and ON control |
| Humidity Meter | Monitoring humidity readings |

These devices connect to the home wireless router and register with the remote IoT server.

Once registered, their status and available control options are displayed on the centralized dashboard.

## 8. Physical Network Connections

The following connections are implemented in the simulation:

| Source Device | Destination Device | Connection |
|---|---|---|
| Home Wireless Router WAN | Core Router GigabitEthernet 0/0 | Copper Straight-Through |
| Core Router GigabitEthernet 0/1 | Ethernet Switch | Copper Straight-Through |
| Ethernet Switch | Remote IoT Server FastEthernet 0 | Copper Straight-Through |
| Desktop PC FastEthernet | Home Router LAN Port | Copper Straight-Through |
| Laptop | Home Wireless Router | Wireless |
| Smartphone | Home Wireless Router | Wireless |
| Smart IoT Devices | Home Wireless Router | Wireless |

The wireless laptop uses a WPC300N wireless module as specified in the project configuration.

## 9. IP Addressing Configuration

IP addressing is an important part of the network because it enables communication between devices and different network segments.

### 9.1 WAN and Server Network Configuration

| Device / Interface | IP Address | Subnet Mask |
|---|---|---|
| Home Router WAN | 10.1.1.2 | 255.255.255.0 |
| Core Router Gi0/0 | 10.1.1.1 | 255.255.255.0 |
| Core Router Gi0/1 | 10.1.2.1 | 255.255.255.0 |
| Remote IoT Server | 10.1.2.2 | 255.255.255.0 |

**Default Gateway of Home Router WAN:** 10.1.1.1

**Default Gateway of Remote IoT Server:** 10.1.2.1

**DNS Server Address:** 10.1.2.2

### 9.2 Home LAN Configuration

The home wireless router provides DHCP services to connected devices.

| Parameter | Configuration |
|---|---|
| LAN IP Address | 192.168.0.1 |
| Subnet Mask | 255.255.255.0 |
| DHCP Service | Enabled |
| Starting IP Address | 192.168.0.100 |
| Maximum Number of Users | 50 |
| DHCP Address Range | 192.168.0.100 – 192.168.0.149 |

The DHCP server automatically assigns IP addresses to connected clients and smart appliances.

**Note:** The original report contains inconsistent LAN addressing information between its addressing table and router configuration. The values above follow the router configuration screenshot. The actual Packet Tracer configuration should be treated as authoritative.

## 10. Wireless Network Configuration

The home wireless router broadcasts separate wireless networks for primary IoT devices and guest clients.

### 10.1 Primary IoT Networks

| Frequency Band | SSID |
|---|---|
| 2.4 GHz | iot 4G |
| 5 GHz Band 1 | iot 5G 1 |
| 5 GHz Band 2 | iot 5G 2 |

### 10.2 Guest Networks

| Frequency Band | SSID |
|---|---|
| 2.4 GHz | guest 4G |
| 5 GHz Band 1 | guest 5G 1 |
| 5 GHz Band 2 | guest 5G 2 |

### 10.3 Wireless Security

The wireless networks use WPA2-Personal authentication with AES encryption.

This provides password-based authentication and encryption for wireless communication.

The guest wireless networks are configured separately from the primary IoT wireless networks to support guest connectivity isolation.

## 11. IoT Server Configuration

The remote IoT server is configured to provide centralized device registration and management.

| Parameter | Value |
|---|---|
| Server IP Address | 10.1.2.2 |
| Subnet Mask | 255.255.255.0 |
| Default Gateway | 10.1.2.1 |
| DNS Server | 10.1.2.2 |
| IoT Registration Service | Enabled |

The IoT Registration Service is activated through the server's Services configuration.

After enabling the service, an administrator registers an account that can be used to authenticate smart devices.

Each IoT device is configured with the remote server address and appropriate account credentials.

Once authenticated, the device appears on the centralized IoT dashboard.

## 12. Working Principle

The Smart Home IoT Network operates through four main phases.

### Phase 1: Network Initialization and IP Addressing

Initially, the home wireless router and core Internet router are configured with their respective IP addresses.

The DHCP service is enabled on the home router to automatically assign IP addresses to local devices.

The core router is configured with two interfaces to connect the home network and remote server network.

The remote IoT server is assigned a static IP address and its IoT Registration Service is enabled.

### Phase 2: Wireless Endpoint Association and Security

The home router broadcasts the configured primary and guest wireless SSIDs.

Smart appliances, laptops, and smartphones connect to their designated wireless networks using the configured WPA2 security.

After successful wireless authentication, devices obtain their IP configuration through DHCP.

### Phase 3: IoT Server Registration

An administrator accesses the remote IoT server through a web browser.

The IoT Registration Service is enabled, and a user account is configured.

Each smart appliance is individually configured with the remote IoT server address and authentication details.

After successful registration, the devices become visible on the centralized management dashboard.

### Phase 4: Real-Time Monitoring and Remote Control

Once the devices are registered, users can access the IoT dashboard from authorized client devices.

The dashboard allows users to:

- Switch the Air Conditioner ON or OFF.
- Change the Smart Fan speed.
- Turn the Smart Lamp ON, OFF, or DIM.
- Lock and unlock the Smart Door.
- Open and close the Garage Door.
- Monitor humidity readings from the Humidity Meter.

The dashboard displays the current device states and provides controls for available operations.

## 13. Testing and Verification

The network is tested using Cisco Packet Tracer to verify connectivity and IoT functionality.

### 13.1 Connectivity Testing

The `ping` command is used from the desktop PC to test communication with the remote IoT server.

Command:

```bash
ping 10.1.2.2
```

The simulation shows successful replies from the remote server.

The connectivity test displayed:

- Packets Sent: 4
- Packets Received: 4
- Packet Loss: 0%

This confirms successful communication between the tested client and the remote IoT server in the simulation.

### 13.2 IoT Device Testing

The centralized dashboard is used to verify the functionality of the connected smart appliances.

The following operations are tested:

- Air Conditioner power control.
- Smart Fan speed control.
- Smart Door locking and unlocking.
- Garage Door operation.
- Smart Lamp brightness control.
- Humidity Meter readings.

The dashboard displays the registered devices and their corresponding control options.

### 13.3 Testing Results

The simulation demonstrates:

- Successful wireless connectivity.
- Dynamic IP address allocation.
- Communication between the home network and remote server.
- Successful IoT device registration.
- Centralized smart appliance monitoring and control.

## 14. Challenges Addressed

The project demonstrates solutions to several common networking challenges:

**Centralized Management:** A remote IoT registration server provides a centralized platform for registering and managing smart home devices.

**Wireless Security:** WPA2-Personal with AES encryption is configured to secure wireless communication.

**Dynamic IP Addressing:** DHCP reduces the need for manually configuring IP addresses on individual home devices.

**Network Interconnectivity:** The core router enables communication between the home network and the remote server subnet.

**Remote Accessibility:** The IoT dashboard allows users to monitor and control connected appliances through authorized client devices.

## 15. Applications

The concepts implemented in this project can be applied to:

- Smart residential automation.
- Remote appliance management.
- Smart lighting systems.
- Automated climate control.
- Smart access control systems.
- Environmental monitoring.
- Centralized IoT device management.

## 16. Conclusion

The Smart Home IoT Network was designed, configured, and simulated using Cisco Packet Tracer.

The project integrates multiple smart home appliances, wireless networking, DHCP-based IP addressing, WAN routing, wireless security, and a remote IoT registration server into a single network architecture.

The implementation demonstrates how different networking technologies can work together to enable centralized monitoring and remote control of smart home devices.

Through this project, practical knowledge was gained in network topology design, router and switch configuration, IP addressing, wireless connectivity, troubleshooting, and IoT integration.

## 17. Future Enhancements

The project can be extended in the following ways:

- Implement more advanced network segmentation for IoT and guest devices.
- Introduce firewall rules and access control policies.
- Expand the network with additional smart sensors and appliances.
- Implement automated device actions based on sensor readings.
- Add more monitoring capabilities for environmental conditions.
- Explore more advanced network management and security configurations.

## 18. References

- Cisco Packet Tracer – Network Simulation Tool.
- Cisco Networking Academy – Networking Fundamentals.
- Cisco Packet Tracer IoT and Smart Home Simulation Resources.
