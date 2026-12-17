# Network-Infrastructure-Design-Security-Assessment
Assessing the network infrastructure and security
# Small Office Network Infrastructure Design & Security Assessment

## 1. Project Overview

This project involves designing, analysing and assessing the security of a small office network using practical networking and cybersecurity tools.

The assessment uses a wireless router, laptop, smartphone and Kali Linux virtual machine to investigate network infrastructure, identify connected devices, analyse network traffic, examine exposed services and evaluate basic network security configurations.

The project demonstrates practical skills in network administration, network reconnaissance, traffic analysis, vulnerability assessment and security hardening.

## 2. Problem Statement

Small office networks often operate with limited network monitoring, inadequate security configurations and insufficient documentation of connected devices and exposed services.

These weaknesses can increase the risk of unauthorized network access, information exposure and network-based attacks.

This project addresses these challenges by conducting a practical network security assessment, identifying potential weaknesses and recommending appropriate security improvements.

## 3. Project Objectives

The main objectives are to:

- Identify and document network infrastructure.
- Determine IP addressing, subnet masks and default gateways.
- Discover active devices on the local network.
- Identify open ports and running services on authorized devices.
- Analyse network communication and protocols.
- Assess wireless router security configurations.
- Identify potential network vulnerabilities and misconfigurations.
- Implement appropriate network security improvements.
- Validate security improvements through testing.
- Produce professional technical documentation.

## 4. Laboratory Environment

The project uses the following equipment and software:

| Component | Purpose |
|---|---|
| Wireless Router | Network connectivity and gateway |
| Laptop | Primary workstation |
| Kali Linux | Network security assessment |
| Nmap | Network discovery and port scanning |
| Wireshark | Network packet analysis |
| Zenmap | The network mapping
| ARP-scan | Local network device discovery |

## 5. Network Architecture

The laboratory consists of a wireless router connecting the laptop and smartphone to a local network. Kali Linux runs inside VirtualBox using a bridged network adapter.

### Proposed Network Topology

```text
                INTERNET
                    |
              WIRELESS ROUTER
                    |
             LOCAL NETWORK (LAN)
                    |
          +---------+---------+
          |                   |
        LAPTOP            SMARTPHONE
          |
      KALI LINUX
   (Security Assessment)
```

The actual topology and addressing information will be documented after network reconnaissance.

## 6. Project Scope

The assessment covers:

1. Network configuration and reconnaissance.
2. Network discovery and device enumeration.
3. Network traffic analysis.
4. Wireless router security assessment.
5. Network vulnerability assessment.
6. Security hardening and remediation.
7. Testing and validation.
8. Technical documentation and reporting.

## 7. Methodology

The project follows a structured security assessment methodology.

### Phase 1: Network Configuration and Reconnaissance
- Configure VirtualBox networking.
- Identify network interfaces.
- Determine IP addresses and subnet masks.
- Identify the default gateway.
- Examine DNS configuration.
- Verify network connectivity.

### Phase 2: Network Discovery and Enumeration
- Identify active network devices.
- Discover IP and MAC addresses.
- Perform authorized port scanning.
- Identify running services.
- Document network devices and exposed services.

### Phase 3: Network Traffic Analysis
- Capture network traffic using Wireshark.
- Analyse ARP communication.
- Examine DHCP and DNS traffic.
- Analyse ICMP communication.
- Investigate TCP connections and handshakes.

### Phase 4: Router Security Assessment
- Examine wireless encryption.
- Review router administrator security.
- Check WPS configuration.
- Review firewall settings.
- Examine firmware status.
- Identify unnecessary network exposure.

### Phase 5: Vulnerability Assessment
- Identify potential security weaknesses.
- Evaluate identified risks.
- Classify findings according to severity.
- Document supporting evidence.

### Phase 6: Security Hardening
- Improve wireless security.
- Strengthen administrative credentials.
- Disable unnecessary services and features.
- Review firewall configuration.
- Apply available firmware updates.

### Phase 7: Testing and Validation
- Repeat network discovery.
- Verify security configurations.
- Compare assessment results.
- Document remediation effectiveness.

## 8. Expected Deliverables

The project aims to produce:

- Network topology diagram.
- IP addressing documentation.
- Network device inventory.
- Nmap scanning results.
- Wireshark packet analysis.
- Router security assessment.
- Vulnerability assessment report.
- Security hardening recommendations.
- Final technical assessment report.

## 9. Skills Demonstrated

- Computer Networking
- TCP/IP and Network Protocols
- IPv4 Addressing and Subnetting
- Network Reconnaissance
- Network Enumeration
- Port and Service Discovery
- Packet Analysis
- Network Security Assessment
- Vulnerability Identification
- Security Hardening
- Technical Documentation
- Linux Command-Line Administration


## 10. Security and Ethical Considerations

All testing is conducted within an authorized laboratory environment.

- Only owned or explicitly authorized devices are assessed.
- Network scanning is conducted for legitimate security assessment purposes.
- No unauthorized access to third-party systems is attempted.
- Sensitive information and credentials are excluded from published evidence.
- Security improvements are implemented with appropriate consideration for network availability.


## 13. Conclusion

This project provides practical exposure to network infrastructure, network administration and cybersecurity assessment.

It aims to demonstrate how network discovery, traffic analysis, security configuration reviews and vulnerability assessment can be combined to improve the security posture of a small office network.

---

**Author:** Moses Ndua

**Field:** Cybersecurity and Network Security

**Platform:** Kali Linux | GitHub
