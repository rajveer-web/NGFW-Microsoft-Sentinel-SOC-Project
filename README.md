
# NGFW and Microsoft Sentinel – SOC Project

## 1. Project Overview

This project focuses on building a cloud-based **Security Operations Center (SOC) monitoring environment** using **Microsoft Azure, FortiGate Next-Generation Firewall (NGFW), and Microsoft Sentinel**.

The objective is to design a secure network environment, protect two servers behind a firewall, monitor network traffic, collect security logs, detect suspicious activities, and investigate security incidents.

This project demonstrates practical knowledge of **cloud security, network security, firewall management, SIEM monitoring, threat detection, and incident response**.

## 2. Project Objectives

- Build a secure network infrastructure in Microsoft Azure.
- Configure network segmentation using virtual networks and subnets.
- Deploy FortiGate Next-Generation Firewall.
- Protect internal servers using firewall policies.
- Configure network routing through the firewall.
- Enable Intrusion Prevention System (IPS).
- Forward firewall logs to Microsoft Sentinel.
- Monitor and analyse security events.
- Create KQL queries to identify suspicious activities.
- Configure Sentinel analytics rules.
- Investigate and respond to security incidents.

## 3. Technologies Used

- **Microsoft Azure** – Cloud infrastructure platform.
- **Azure Virtual Network (VNet)** – Provides network connectivity.
- **Azure Bastion** – Provides secure access to virtual machines.
- **Azure Virtual Machines** – Hosts Windows and Ubuntu servers.
- **FortiGate NGFW** – Provides firewall protection and intrusion prevention.
- **Windows Server** – Hosts the Windows environment.
- **Ubuntu Linux** – Used for Linux administration and log forwarding.
- **Log Analytics Workspace** – Collects and stores security logs.
- **Microsoft Sentinel** – Provides SIEM monitoring and incident investigation.
- **Syslog / CEF** – Used for security log forwarding.
- **Kusto Query Language (KQL)** – Used to search and analyse security events.
- **MITRE ATT&CK Framework** – Used to classify attack techniques.

## 4. Network Architecture

The project uses an Azure Virtual Network with a FortiGate firewall protecting two internal servers.

### Network Configuration

| Network Component | Configuration |
|---|---|
| Virtual Network | Cyber Lab |
| VNet Address Space | 10.10.0.0/16 |
| WAN Subnet | CY-WAN |
| WAN Address Range | 10.1.0.0/24 |
| Additional External Subnet | CY-LIGHT |
| Additional External Range | 10.1.99.0/24 |
| DMZ Subnet | CY-DMZ |
| DMZ Address Range | 10.1.200.0/24 |
| Bastion Subnet | Bastion Service |
| Bastion Address Range | 10.1.98.0/24 |
| Firewall External Interface | 10.1.0.4 |
| Firewall Internal Interface | 10.1.200.4 |
| Server 1 Private IP | 10.1.200.5 |
| Server 2 Private IP | 10.1.200.6 |
| DMZ Gateway | 10.1.200.1 |

**Note:** The network values are transcribed from the supplied project diagram. The VNet address space and subnet ranges must be validated against the original lab configuration before deployment.

### Network Security Design

- External network traffic connects to the FortiGate firewall.
- FortiGate inspects network traffic before allowing access to protected resources.
- Windows and Ubuntu servers are located inside the DMZ subnet.
- Azure Bastion provides administrative access to the servers.
- Network routing is configured to send protected server traffic through the firewall.
- Firewall logs are forwarded to Microsoft Sentinel for security monitoring.

## 5. Project Implementation

### Phase 1: Azure Infrastructure Setup

- Create an Azure Resource Group.
- Configure an Azure Virtual Network.
- Create WAN, DMZ and Bastion subnets.
- Deploy Azure Bastion.
- Verify network configuration.

### Phase 2: FortiGate Firewall Deployment

- Deploy FortiGate NGFW from Azure Marketplace.
- Configure external and internal network interfaces.
- Configure firewall policies.
- Configure Network Address Translation (NAT).
- Configure network routing.

### Phase 3: Server Deployment

- Deploy Windows Server.
- Deploy Ubuntu Linux Server.
- Assign private IP addresses.
- Configure secure server access using Azure Bastion.
- Verify server connectivity.

### Phase 4: Network Security and IPS Configuration

- Configure traffic routing through FortiGate.
- Configure firewall security policies.
- Enable Intrusion Prevention System (IPS).
- Monitor suspicious network activities.
- Verify firewall security events.

### Phase 5: Microsoft Sentinel Integration

- Create a Log Analytics Workspace.
- Enable Microsoft Sentinel.
- Configure the Fortinet CEF data connector.
- Configure Syslog forwarding through Ubuntu.
- Verify firewall logs in the CommonSecurityLog table.

### Phase 6: Threat Detection and Monitoring

- Create KQL detection queries.
- Identify suspicious firewall events.
- Configure scheduled analytics rules.
- Map detections to MITRE ATT&CK.
- Generate and review security alerts.

### Phase 7: Incident Investigation and Response

- Investigate generated security incidents.
- Analyse source and destination IP addresses.
- Review firewall security events.
- Identify suspicious activities.
- Document investigation findings.
- Apply appropriate containment actions.
- Prepare an incident report.

## 6. Security Detection Scenario

**Use Case: Suspicious RDP Connection Attempts**

This lab demonstrates how suspicious Remote Desktop Protocol (RDP) connection activity can be detected using FortiGate IPS and Microsoft Sentinel.

### Detection Process

1. Monitor incoming network connections.
2. Identify suspicious RDP connection attempts.
3. Detect matching activity using FortiGate IPS.
4. Forward firewall logs to Microsoft Sentinel.
5. Analyse events using KQL.
6. Generate a Sentinel security alert.
7. Investigate the incident.
8. Document the response and findings.

### MITRE ATT&CK Mapping

- **T1110 – Brute Force**
- **T1110.001 – Password Guessing**

## 7. Microsoft Sentinel Monitoring

Microsoft Sentinel is used to collect, analyse and investigate security events.

**Key Activities:**

- Configure Log Analytics Workspace.
- Integrate FortiGate firewall logs.
- Monitor CommonSecurityLog events.
- Create KQL detection queries.
- Configure scheduled analytics rules.
- Investigate security incidents.
- Document security findings.

## 8. Incident Response

The incident response process includes:

1. **Detection:** Identify suspicious network activity.
2. **Alerting:** Generate an alert using Microsoft Sentinel.
3. **Investigation:** Analyse the source IP, destination IP and firewall logs.
4. **Classification:** Determine whether the activity is suspicious or a confirmed security incident.
5. **Containment:** Apply appropriate firewall restrictions.
6. **Documentation:** Record findings and response actions.
7. **Recommendations:** Identify improvements to strengthen network security.

## 9. Project Evidence and Screenshots

The following evidence will be added as the project progresses:

- Azure Resource Group configuration.
- Virtual Network and subnet configuration.
- Azure Bastion deployment.
- FortiGate firewall dashboard.
- FortiGate network interface configuration.
- Windows and Ubuntu server deployment.
- Firewall traffic logs.
- IPS detection events.
- Microsoft Sentinel log records.
- KQL query results.
- Analytics rule configuration.
- Sentinel security incident.
- Incident investigation and response evidence.

## 10. Skills Demonstrated

This project demonstrates practical knowledge of:

- Microsoft Azure Cloud Security.
- Network Architecture and Segmentation.
- Firewall Administration.
- FortiGate NGFW.
- Intrusion Prevention Systems (IPS).
- Windows and Linux Administration.
- Security Information and Event Management (SIEM).
- Security Log Collection and Monitoring.
- KQL Query Development.
- Threat Detection and Analysis.
- Security Incident Investigation.
- Incident Response.
- MITRE ATT&CK Framework.

## 11. Cost Management

Azure resources can generate charges while deployed.

Cost management activities include:

- Monitor Azure Cost Analysis.
- Configure budget alerts.
- Review virtual machine costs.
- Monitor FortiGate Marketplace charges.
- Check Azure Bastion charges.
- Monitor Log Analytics and Sentinel ingestion costs.
- Delete unused resources after completing the lab.
- Verify that costs have stopped increasing after cleanup.

## 12. Project Status

**Status:** In Progress

**Project Type:** Educational Cybersecurity Lab

Implementation, configuration, testing, screenshots and documentation will be updated as each project phase is completed.

## 13. Disclaimer

This project is developed for educational and cybersecurity training purposes in an authorised lab environment.

All security testing is restricted to systems owned or authorised for testing.

No unauthorised third-party systems are targeted.
