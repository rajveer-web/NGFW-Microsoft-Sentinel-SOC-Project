##NGFW and Microsoft Sentinel – SOC Project##
1. Project Overview

This project focuses on building a cloud-based Security Operations Center (SOC) monitoring environment using Microsoft Azure, FortiGate Next-Generation Firewall (NGFW), and Microsoft Sentinel.

The objective is to design a secure network environment, protect two servers behind a firewall, monitor network traffic, collect security logs, detect suspicious activities, and investigate security incidents.

This project demonstrates practical knowledge of cloud security, network security, firewall management, SIEM monitoring, threat detection, and incident response.

2. Project Objectives
Build a secure network infrastructure in Microsoft Azure.
Configure network segmentation using virtual networks and subnets.
Deploy FortiGate Next-Generation Firewall.
Protect internal servers using firewall policies.
Configure network routing through the firewall.
Enable Intrusion Prevention System (IPS).
Forward firewall logs to Microsoft Sentinel.
Monitor and analyse security events.
Create KQL queries to identify suspicious activities.
Configure Sentinel analytics rules.
Investigate and respond to security incidents.
3. Technologies Used
Microsoft Azure
Azure Virtual Network
Azure Bastion
Azure Virtual Machines
FortiGate NGFW
Windows Server
Ubuntu Linux
Log Analytics Workspace
Microsoft Sentinel
Syslog / CEF
Kusto Query Language (KQL)
MITRE ATT&CK Framework
4. Network Architecture

The project uses an Azure-based network architecture with a FortiGate firewall protecting two internal servers.

Network Components
Component	Configuration
Virtual Network	Cyber Lab
VNet Address Space	10.10.0.0/16 (to be verified)
WAN Subnet	CY-WAN
WAN Address Range	10.1.0.0/24
Additional External Subnet	CY-LIGHT
Additional External Range	10.1.99.0/24
DMZ Subnet	CY-DMZ
DMZ Address Range	10.1.200.0/24
Bastion Subnet	Bastion Service
Bastion Address Range	10.1.98.0/24
Firewall External Interface	10.1.0.4
Firewall Internal Interface	10.1.200.4
Server 1	10.1.200.5
Server 2	10.1.200.6
Network Security Design
External network traffic connects to the FortiGate firewall.
FortiGate inspects network traffic before allowing access to protected resources.
Both servers are located in the DMZ subnet.
Azure Bastion provides administrative access to the servers.
Network routing is configured to send protected server traffic through the firewall.

See the Architecture folder for the network diagram.

5. Project Implementation
Phase 1: Azure Infrastructure
Create Azure Resource Group.
Configure Virtual Network.
Create WAN, DMZ and Bastion subnets.
Deploy Azure Bastion.
Phase 2: FortiGate Firewall Deployment
Deploy FortiGate NGFW from Azure Marketplace.
Configure external and internal interfaces.
Configure firewall policies.
Configure NAT and routing.
Phase 3: Server Deployment
Deploy Windows Server.
Deploy Ubuntu Linux Server.
Assign private IP addresses.
Configure secure access using Azure Bastion.
Phase 4: Network Security and IPS
Configure traffic routing through FortiGate.
Configure firewall security policies.
Enable Intrusion Prevention System.
Monitor suspicious network activities.
Phase 5: Microsoft Sentinel Integration
Create Log Analytics Workspace.
Enable Microsoft Sentinel.
Configure Fortinet CEF log collection.
Configure Syslog forwarding.
Verify firewall logs in CommonSecurityLog.
Phase 6: Threat Detection
Create KQL detection queries.
Identify suspicious firewall events.
Configure scheduled analytics rules.
Map detections to MITRE ATT&CK.
Phase 7: Incident Investigation and Response
Investigate generated security incidents.
Analyse source and destination IP addresses.
Review firewall security events.
Document investigation findings.
Apply appropriate containment actions.
6. Security Detection Scenario

Use Case: Suspicious RDP Connection Attempts

The lab explores how suspicious Remote Desktop connection activity can be detected using FortiGate IPS and Microsoft Sentinel.

MITRE ATT&CK mapping:

T1110 – Brute Force
T1110.001 – Password Guessing
7. Evidence and Documentation

The repository includes evidence and documentation from the lab implementation:

Azure network configuration.
FortiGate firewall configuration.
Firewall traffic and IPS logs.
Microsoft Sentinel security events.
KQL detection queries.
Analytics rule configuration.
Security incident investigation.
Incident response report.
8. Skills Demonstrated
Microsoft Azure Cloud Security
Network Architecture
Network Segmentation
FortiGate Firewall Administration
Intrusion Prevention Systems
Windows and Linux Administration
SIEM Monitoring
Security Log Collection
KQL Query Development
Threat Detection
Incident Investigation
Incident Response
MITRE ATT&CK Framework
9. Project Status

In Progress – Azure infrastructure deployment, firewall configuration, security monitoring, and evidence collection.

10. Disclaimer

This project is developed for educational and cybersecurity training purposes in an authorised lab environment.

All testing is restricted to systems owned or authorised for testing.
