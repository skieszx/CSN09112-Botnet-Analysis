# 05 – Network Isolation

## 1. Objective

The objective of this stage was to restrict external network
connectivity whilst maintaining communication between the
internal virtual machines, providing a controlled environment
for subsequent security analysis.

## 2. Routing Configuration

The routing tables of both virtual machines were examined
to establish their default gateways and network configuration
prior to isolation.

| Machine | IP Address | Default Gateway |
|---------|------------|-----------------|
| Ubuntu | 192.168.10.7 | 192.168.10.254 |
| Windows 7 | 192.168.11.7 | 192.168.11.254 |

## 3. Network Isolation

External connectivity was restricted by suspending the
connection between the NAT1 node and the WAN switch within
GNS3.

This preserved the existing network architecture and
pfSense configuration while disconnecting the identified
external network path.

## 4. External Connectivity Testing

External connectivity was tested using ICMP echo requests
to 8.8.8.8 from both virtual machines.

An additional HTTP client test was performed on Ubuntu
to assess external hostname resolution.

| Test | Result |
|------|--------|
| Ubuntu to 8.8.8.8 | 100% packet loss |
| Windows to 8.8.8.8 | 100% packet loss |
| Ubuntu DNS resolution | Timeout after 5 seconds |

## 5. Internal Connectivity Testing

Bidirectional ICMP connectivity was tested between the
Ubuntu and Windows virtual machines following the
suspension of the NAT connection.

| Source | Destination | Packet Loss | Average RTT |
|--------|-------------|-------------|-------------|
| Ubuntu | Windows | 0% | 1.528 ms |
| Windows | Ubuntu | 0% | 1 ms |

## 6. Findings

The results demonstrated that suspending the NAT connection
prevented successful external ICMP communication and Ubuntu
DNS resolution during testing.

Internal communication between the LAN and DMZ remained
operational, with both virtual machines recording zero
packet loss.

These findings provide evidence of external network
isolation for the tested traffic. Further verification
would be required to establish comprehensive isolation
across all protocols and potential network paths.

## 7. Supporting Evidence
- [Ubuntu Routing Table](23-ubuntu-routing-table.png)
- [Windows Routing Table](24-windows-routing-table.png)
- [Suspended NAT Connection](25-gns3-nat-suspended.png)
- [Ubuntu External Connectivity](26-ubuntu-external-connectivity.png)
- [Windows External Connectivity](27-windows-external-connectivity.png)
- [Ubuntu Internal Connectivity](28-ubuntu-internal-connectivity.png)
- [Windows Internal Connectivity](29-windows-internal-connectivity.png)
