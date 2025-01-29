# SYS-265-02: System Admin. & Network Services II - Spring 2025 (2025SP)

Welcome to SYS-265! In this course, we will take Systems Administration to the next level and see how the skills we learned in Sys Admin I can be extended to larger, more comprehensive, and distributed environments.

---

## Week 1

In Week 1, we focus on building and configuring a basic network infrastructure that will serve as the foundation for future labs. We will configure servers, set up a routed network (LAN and WAN), and introduce Server 2019 Desktop and Core. These systems will be used in subsequent activities, and it is essential that this initial setup is done correctly to ensure smooth operation for the labs that follow.

---

## Lab00 - Routing and Windows

### Overview
This lab will rely on some of the skills you have already learned in Systems Administration 1 and Network Protocols. The goal is to build a realistic server environment consisting of a routed network (LAN and WAN), while introducing Server 2019 Desktop and Core and the systems required to manage them. It’s important that you make this a reliable build that you have total familiarity with because subsequent activities will use this architecture as a point of departure.

---

### Requirements

#### FW01 - Firewall
- **Description**: pfSense will serve as the firewall/router for this network.
- **Configuration**:
  - WAN interface IP: Your assigned public IP.
  - LAN interface IP: 10.0.5.2/24.
  - Gateway: 10.0.17.2.
  - DNS: 8.8.8.8.
  
#### WKS-01 - Windows 10 Desktop
- **IP Configuration**: Static IP of 10.0.5.100, subnet 255.255.255.0, Gateway 10.0.5.2.
- **Hostname**: wks01-yourname.
- **Actions**: Set up a local administrator account.

#### AD01 - Server Core
- **Configuration**: 
  - IP: 10.0.5.5, Gateway: 10.0.5.2, DNS: 10.0.5.2.
  - Hostname: ad01-yourname.
- **Active Directory Setup**: Install Active Directory with PowerShell commands.

#### MGMT01 - Server 2019 with GUI
- **Configuration**:
  - IP: 10.0.5.10, Gateway: 10.0.5.2.
  - DNS: Set to the IP of the new DNS server.
  - Hostname: mgmt01-yourname.
- **Action**: Join it to the domain and manage AD01 via Server Manager.

---

### Deliverables

1. **Deliverable 1**: Invoke PowerShell on MGMT01 and query Active Directory for your three Windows computers.

![pic1](https://github.com/user-attachments/assets/022cbd1c-8520-46d9-9e50-046017aa2367)

2. **Deliverable 2**: Enumerate your two named domain users (first.lastname and first.lastname-adm).

![pic2](https://github.com/user-attachments/assets/6891bb93-b9c2-42b2-9a68-d2fc5fdf6fd3)

3. **Deliverable 3**: Print your DNS server address and DNS A records.

![pic3](https://github.com/user-attachments/assets/edd4e4e0-4d5a-4c48-8cfd-67389177eb91)

4. **Deliverable 4**: Check the first 3 hops of your route using PowerShell or tracert. Provide a screenshot.

![pic4](https://github.com/user-attachments/assets/2bf6d8a3-7e6a-47e1-abb0-bb2c56dc2000)

5. **Deliverable 5**: Enumerate all PTR records and provide the command and output.

![pic5](https://github.com/user-attachments/assets/a421c58c-6747-4432-9af9-136f46ed9e37)

