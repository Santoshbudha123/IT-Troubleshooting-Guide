# Practical Lab 01: Network Troubleshooting on macOS

## Author

- Name: Santosh Budha
- Date: 26 December 2026
- Location: Sydney, Australia
- Environment: macOS / MacBook Pro
- Project Type: Personal Hands-on IT Support Lab

## 1. Objective

The objective of this practical lab is to develop hands-on
network troubleshooting skills using macOS Terminal.

The lab focuses on identifying network interfaces,
examining IP configuration, checking routing,
testing internet connectivity, verifying DNS resolution
and testing HTTPS communication.

## 2. Tools and Technologies

- macOS Terminal
- Command Line Interface (CLI)
- TCP/IP
- IPv4 and IPv6
- DNS
- NAT64 and CLAT
- ICMP
- HTTPS
- GitHub

## 3. Network Interface Identification

Commands executed:

    ifconfig
    ifconfig en0
    ipconfig getifaddr en0

### Observations

- Network interface: en0
- Interface status: Active
- MTU: 1500
- IPv6 configuration: Available
- NAT64 prefix: Present
- CLAT46 configuration: Present
- Conventional IPv4 address query: No output

### Analysis

The network configuration is consistent with an IPv6-based
network using translation mechanisms to support IPv4
connectivity.

The absence of a conventional IPv4 address from the
ipconfig command did not necessarily indicate a fault.

Further connectivity tests were performed to verify
network functionality.

## 4. Default Gateway and Routing

Commands executed:

    route -n get default
    route -n get -inet6 default

### Observations

- IPv4 default route: Present
- Conventional IPv4 gateway: Not displayed
- IPv6 default gateway: Identified
- Network interface: en0

### Analysis

The routing configuration was consistent with the
observed IPv6 and IPv4 translation environment.

## 5. Internet Connectivity Test

Command executed:

    ping -c 4 8.8.8.8

### Actual Results

| Metric | Result |
|---|---|
| Packets transmitted | 4 |
| Packets received | 4 |
| Packet loss | 0.0% |
| Minimum latency | 30.899 ms |
| Average latency | 43.730 ms |
| Maximum latency | 61.457 ms |
| Standard deviation | 12.856 ms |

### Individual Packet Response Times

| Packet | Response Time |
|---|---|
| Packet 1 | 61.457 ms |
| Packet 2 | 32.057 ms |
| Packet 3 | 50.508 ms |
| Packet 4 | 30.899 ms |

### Analysis

All four ICMP packets received successful responses.

No packet loss was observed during the test, confirming
reachability to the selected external IPv4 destination.

The test represents a short connectivity sample rather
than a long-term network performance assessment.

## 6. DNS Resolution Test

Command executed:

    nslookup google.com

### Actual Results

- Domain: google.com
- Resolved IPv4 address: 142.251.222.238
- DNS resolution: Successful

### Analysis

The configured DNS resolver successfully translated
the requested domain name into an IPv4 address.

No DNS resolution failure was observed during the test.

## 7. HTTPS Connectivity Test

Command executed:

    curl -I https://www.google.com

### Actual Results

    HTTP/2 200
    server: gws

### Analysis

The server returned an HTTP 200 response, confirming
successful HTTPS communication with the selected website.

The test retrieved HTTP response headers without
downloading the full webpage content.

## 8. Diagnostic Summary

| Diagnostic Test | Status |
|---|---|
| Network interface identification | Completed |
| IP configuration analysis | Completed |
| IPv4 routing inspection | Completed |
| IPv6 gateway identification | Completed |
| External connectivity test | Successful |
| DNS resolution test | Successful |
| HTTPS connectivity test | Successful |

## 9. Skills Developed

- Command-line network diagnostics
- IPv4 and IPv6 fundamentals
- Network interface identification
- Default gateway identification
- DNS troubleshooting
- ICMP connectivity testing
- Network latency analysis
- HTTPS connectivity verification
- Technical documentation
- Systematic problem-solving

## 10. Conclusion

This practical lab demonstrated a systematic approach
to network troubleshooting using macOS Terminal.

The network interface was active, external connectivity
was successful, DNS resolution was functional and the
HTTPS request returned an HTTP 200 response.

The lab also provided practical exposure to an IPv6
network environment using NAT64 and CLAT translation.

No connectivity fault was identified during the tests.

## 11. Security and Privacy

Personal IP addresses, MAC addresses, gateway identifiers,
device identifiers and HTTP cookie values have been
excluded from this public documentation.

## 12. Future Improvements

- Perform controlled DNS failure simulations.
- Investigate packet loss and network latency.
- Practise network troubleshooting on Windows.
- Create simulated IT support tickets.
- Build network simulations using Cisco Packet Tracer.
- Develop a Python-based network diagnostic tool.
