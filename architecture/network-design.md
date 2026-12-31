
# Azure Network Architecture

## 1. Project Overview

This document describes the Azure network architecture for the NGFW and Microsoft Sentinel SOC Monitoring Project.

The environment uses Microsoft Azure, FortiGate Next-Generation Firewall (NGFW), Azure Bastion and virtual machines to build a secure cloud network.

The objective is to protect internal servers, inspect network traffic and support security monitoring.

## 2. Virtual Network Configuration

| Configuration | Details |
|---|---|
| Virtual Network Name | Cyber Lab |
| Address Space | 10.10.0.0/16 |

## 3. Subnet Configuration

| Subnet Name | IP Address Range | Purpose |
|---|---|---|
| CY_WAN | 10.10.0.0/24 | External firewall network |
| CY_DMZ | 10.10.200.0/24 | Internal server network |
| AzureBastionSubnet | 10.10.98.0/24 | Secure administrative access |

## 4. Network Components

### Azure Virtual Network

Provides the private network infrastructure for the cybersecurity lab.

### CY_WAN

External-facing subnet used for the FortiGate firewall network interface.

### CY_DMZ

Internal subnet designed to host the protected Windows and Ubuntu servers.

### Azure Bastion

Provides secure administrative access to virtual machines without requiring public IP addresses on the servers.

### FortiGate NGFW

Provides network traffic inspection, firewall policies and intrusion prevention.

## 5. Network Security Design

- Separate external and internal network segments.
- Protect internal servers using FortiGate.
- Control network traffic through firewall policies.
- Use Azure Bastion for administrative access.
- Forward firewall security events to Microsoft Sentinel.

## 6. Security Monitoring

FortiGate security logs will be forwarded to a log collection environment.

Microsoft Sentinel will be used to:

- Collect security events.
- Analyse firewall logs.
- Identify suspicious network activity.
- Generate security alerts.
- Support incident investigation.

## 7. Project Status

Status: In Progress

Network configuration and security monitoring details will be updated as the Azure environment is deployed and verified.
