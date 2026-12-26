# IT Support & Troubleshooting Guide

## Project Overview

This project is a practical IT support knowledge base designed to document common computer, software and networking problems, including their possible causes and troubleshooting procedures.

The objective is to develop practical skills relevant to Level 1 IT Support, Help Desk, Service Desk and Network Support roles.

## Author

- Name: Santosh Budha
- Education: Bachelor of Information Technology
- Currently pursuing: Master of Information Technology
- Location: Sydney, Australia

## Project Objectives

- Develop systematic troubleshooting skills.
- Understand common hardware and software issues.
- Improve computer networking knowledge.
- Develop professional technical documentation.
- Build practical IT support experience through simulated scenarios.

## Troubleshooting Methodology

1. Identify the problem.
2. Gather information from the user.
3. Identify possible causes.
4. Test potential solutions.
5. Implement an appropriate solution.
6. Verify system functionality.
7. Document the findings and resolution.
8. Escalate the issue if necessary.

## Knowledge Base

| Issue | Category | Status |
|---|---|---|
| Slow computer performance | System Support | Documented |
| Wi-Fi connectivity issues | Networking | Documented |
| DNS resolution problems | Networking | Documented |
| Printer connection issues | Hardware | Documented |
| Windows update errors | Software | Documented |
| Microsoft 365 login issues | Application Support | Planned |
| User account access issues | Access Management | Planned |
| VPN connectivity issues | Networking | Planned |

## Case 01: Slow Computer Performance

### Symptoms
- Computer takes a long time to start.
- Applications respond slowly.
- System frequently freezes.

### Possible Causes
- Excessive background applications.
- Insufficient available memory.
- Low disk space.
- Malware or unwanted software.

### Troubleshooting Steps
1. Open Task Manager on Windows.
2. Check CPU, memory and disk usage.
3. Close unnecessary applications.
4. Review startup applications.
5. Check available disk space.
6. Run an approved security scan.
7. Restart the computer and verify performance.

### Expected Outcome
Improved system responsiveness after identifying and addressing the underlying cause.

## Case 02: Wi-Fi Connectivity Issues

### Symptoms
- Unable to connect to Wi-Fi.
- Connected to Wi-Fi but no internet access.
- Frequent network disconnections.

### Possible Causes
- Incorrect Wi-Fi credentials.
- Weak wireless signal.
- Router or network adapter issues.
- Incorrect IP configuration.

### Troubleshooting Steps
1. Confirm Wi-Fi is enabled.
2. Verify the correct network and credentials.
3. Check whether other devices can connect.
4. Disconnect and reconnect to the network.
5. Check IP configuration.
6. Test connectivity to the default gateway.
7. Escalate to the network administrator if unresolved.

### Expected Outcome
Identify the connectivity issue and restore network access where possible.

## Case 03: DNS Resolution Problems

### Symptoms
- Websites fail to load.
- Internet connection appears active.
- Domain names cannot be resolved.

### Windows Diagnostic Commands

    ipconfig /all
    ping 8.8.8.8
    nslookup google.com
    ipconfig /flushdns

### Troubleshooting Steps
1. Verify the device has a valid IP address.
2. Test connectivity to an external IP address.
3. Check domain name resolution using nslookup.
4. Review the configured DNS servers.
5. Clear the DNS cache if appropriate.
6. Retest website accessibility.

### Expected Outcome
Identify DNS-related problems and restore domain name resolution.

## Case 04: Printer Connection Issues

### Troubleshooting Steps
1. Verify the printer is powered on.
2. Check USB or network connectivity.
3. Confirm the correct printer is selected.
4. Review the print queue.
5. Check printer driver availability.
6. Print a test page.
7. Escalate hardware faults if required.

## Case 05: Windows Update Errors

### Troubleshooting Steps
1. Check internet connectivity.
2. Verify available disk space.
3. Record the update error code.
4. Restart the computer.
5. Run the Windows Update troubleshooter.
6. Retry the update.
7. Escalate persistent errors.

## Tools and Technologies

- Windows 10 and Windows 11
- macOS
- Command Prompt
- Task Manager
- TCP/IP
- DNS and DHCP
- Network diagnostic commands
- Git and GitHub

## Skills Demonstrated

- Technical troubleshooting methodology
- Networking fundamentals
- Hardware and software support concepts
- Technical documentation
- Problem-solving
- Incident management fundamentals

## Project Status

This is an ongoing personal learning and portfolio project. The troubleshooting scenarios are educational examples, not records of actual customer incidents. Practical testing and screenshots will be added as the project develops.

## Future Improvements

- Add practical troubleshooting screenshots.
- Create a simulated IT help desk ticketing system.
- Build a network simulation using Cisco Packet Tracer.
- Develop Python scripts for basic network diagnostics.
- Document Microsoft 365 and Active Directory scenarios.
## Hands-on Practical Labs

- [Practical Lab 01: Network Troubleshooting on macOS](Network-Troubleshooting-Lab.md)

This lab demonstrates real network diagnostic testing,
IPv4 and IPv6 configuration analysis, DNS resolution,
latency measurement and HTTPS connectivity verification.
