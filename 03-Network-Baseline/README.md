# 03 – Network Connectivity and Firewall Baseline

## 1. Overview

Prior to conducting the botnet analysis, baseline network 
connectivity was evaluated between the Ubuntu and Windows
virtual machines. The existing pfSense firewall configuration
was also documented to establish a reference point for
subsequent security testing and firewall evaluation.

## 2. Network Connectivity Testing

Bidirectional ICMP echo requests were used to verify
connectivity between the private LAN and DMZ networks.

### Ubuntu to Windows

    ping -c 4 192.168.11.7

### Windows to Ubuntu

    ping 192.168.10.7

### Results

| Metric | Ubuntu to Windows | Windows to Ubuntu |
|--------|-------------------|-------------------|
| Source IP | 192.168.10.7 | 192.168.11.7 |
| Destination IP | 192.168.11.7 | 192.168.10.7 |
| Packets transmitted | 4 | 4 |
| Packets received | 4 | 4 |
| Packet loss | 0% | 0% |
| Minimum latency | 1.223 ms | 1 ms |
| Maximum latency | 2.114 ms | 2 ms |
| Average latency | 1.492 ms | 1 ms |
| TTL | 127 | 63 |

Both connectivity tests completed successfully with
zero packet loss, confirming bidirectional ICMP
communication between the two network segments.

However, successful ICMP communication does not
establish whether other protocols or application
services are permitted by the firewall.

## 3. Initial Firewall Configuration

The existing pfSense firewall rules were inspected
before any experimental modifications were made.

### 3.1 LAN Interface

The LAN interface contained the default IPv4 and IPv6
allow rules, permitting traffic originating from the
LAN subnets towards any destination.

An anti-lockout rule was also present to preserve
administrative access to the firewall.

### 3.2 DMZ Interface (OPT1)

The DMZ interface contained the following IPv4
pass rules.

| Protocol | Destination Port | Service | Action |
|----------|------------------|---------|--------|
| TCP | 80 | HTTP | Allow |
| TCP | 443 | HTTPS | Allow |
| UDP | 53 | DNS | Allow |
| ICMP | Any | ICMP | Allow |

The DMZ configuration was more restrictive than
the LAN configuration, permitting selected services
rather than unrestricted outbound communication.

### 3.3 WAN Interface

No explicit firewall rules were configured on the
WAN interface. The pfSense interface indicated that
unsolicited incoming connections would be blocked
in the absence of applicable pass rules.

## 4. Initial Observations

The connectivity tests demonstrated that the two
virtual machines could exchange ICMP traffic across
their respective network segments.

The firewall configuration demonstrated differences
in the level of access permitted across the LAN
and DMZ interfaces.

External connectivity had previously been observed
from the Ubuntu host. Therefore, network segmentation
alone could not be considered evidence of complete
external isolation.

These findings establish a baseline against which
subsequent firewall modifications and experimental
results can be evaluated.

## 5. Supporting Evidence

- [Ubuntu to Windows connectivity](12-ubuntu-to-windows-connectivity.png)
- [Windows to Ubuntu connectivity](13-windows-to-ubuntu-connectivity.png)
- [pfSense LAN firewall rules](14-pfsense-lan-rules.png)
- [pfSense WAN firewall rules](15-pfsense-wan-rules.png)
- [pfSense DMZ firewall rules](16-pfsense-dmz-rules.png)
