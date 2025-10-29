# Airport-Network-Topology

📌 Project Overview
The Airport Network Topology project is a simulated implementation of a fully functional airport communication and surveillance system using Cisco Packet Tracer. The design integrates multiple airport facilities—such as runways, terminals, hangars, parking areas, control tower, fire station, and security—into one cohesive network for operations, safety, and passenger experience.

This network ensures real-time monitoring, secure communications, and efficient data handling through fiber optics, UTP cabling, VLAN segmentation, and centralized control in the Control Tower.

🏗 Components & Their Roles
1. Runway
Surveillance via IP cameras.
Sensors for aircraft movement & weather monitoring.
Fiber & UTP with PoE for device connectivity.

2. Parking
Security cameras.
WiFi for passengers & staff.

3. Terminal
Passenger WiFi hotspots.
Ticketing & baggage systems.
IP telephony & intercom.

4. Control Tower
Primary communication hub with aircraft.
Connected to radar & surveillance systems.

5. Hangars
Cameras & inventory systems.
Maintenance communication links.

6. Fire Station
Emergency IP communication systems.
Linked to security & control tower.

7. Airport Security
Monitors all camera feeds.
Manages access control systems.

🔌 Network Features
- Centralized Monitoring: Control Tower integrates all systems.
- VLAN Segmentation: Isolates traffic for security & efficiency.
- High-Speed Transmission: Fiber optics for core connections.
- Emergency Response: Real-time coordination between security & fire station.
- Passenger Services: Public WiFi, automated check-ins, and announcements.

🖥 Technical Implementation
Tools & Technologies
- Cisco Packet Tracer
- Layer 2 & Layer 3 switches
- IP Cameras & Sensors (PoE-enabled)
- WiFi Access Points & IP Phones
- DHCP, DNS, and FTP servers

Network Setup Steps
- Design Topology – Define areas & device requirements.
- Add Devices – Place switches, routers, end devices in Packet Tracer.
- Subnetting – Assign IP ranges to each area (e.g., Runway: 192.168.1.0/24).
- Server Configuration – Set up DHCP, DNS, and FTP servers.
- Device Configuration – Assign IPs, connect to VLANs, configure WiFi.
- VLAN Setup – Create VLANs for each airport section.
- Routing – Enable Inter-VLAN routing on Layer 3 switch.
- Testing – Ping tests, service checks, and IP camera simulation.

📂 Repository Contents
|_ AirportNetwork.pkt – Cisco Packet Tracer network file.
|_ Airport Networks Topology.docx – Detailed project documentation.
|_ README.md – Project overview & setup guide.

🚀 How to Run the Project
- Open Cisco Packet Tracer.
- Load the AirportNetwork.pkt file.
- Power on all devices.
- Test connectivity between devices using the ping command.
- Verify services (DHCP, DNS, FTP, IP Cameras).

🎯 Learning Outcomes
Understanding large-scale network design.
VLAN segmentation & inter-VLAN routing.
Implementing centralized monitoring and communication.
Configuring servers and security systems in a simulated environment.
