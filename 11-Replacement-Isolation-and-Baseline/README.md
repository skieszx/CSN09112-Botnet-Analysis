# 11 – Replacement-Isolation-and-Baseline

## 1. Objective

To verify that external network connectivity was unavailable within the replacement Windows Server environment following the completion of baseline data collection.

## 2. Environment Configuration

The virtual network adapter was disconnected from the VirtualBox NAT network following the installation and validation of the analysis tools.

| Component | Configuration |
|---|---|
| Operating System | Windows Server 2022 |
| Hypervisor | Oracle VirtualBox |
| Previous Network Configuration | NAT |
| Network Adapter Status | Disconnected |

## 3. Network Adapter Verification

The following command was executed to verify the network adapter configuration.

    ipconfig /all

The Ethernet adapter reported the following status:

    Media disconnected

No active IPv4 address or default gateway was displayed for the adapter.

## 4. External ICMP Connectivity

External ICMP connectivity was tested using the following command.

    ping 8.8.8.8

| Metric | Result |
|---|---|
| Packets Sent | 4 |
| Packets Received | 0 |
| Packets Lost | 4 |
| Packet Loss | 100% |

All four transmission attempts returned a general failure, consistent with the disconnected network adapter.

## 5. DNS Resolution

External domain name resolution was tested using the following commands.

    nslookup google.com
    nslookup example.com

Both queries returned the following error:

    Default servers are not available

The displayed DNS server address was 127.0.0.1, and neither query received a response.

## 6. Results

| Test | Expected Result | Actual Result | Status |
|---|---|---|---|
| Network Adapter | Disconnected | Media disconnected | Pass |
| External ICMP | Unsuccessful | 100% packet loss | Pass |
| DNS Resolution | Unsuccessful | No response | Pass |

### 6.1 Isolated Network Traffic Baseline

Following network isolation, a five-minute Wireshark capture was
conducted using the Npcap loopback interface.

| Metric | Result |
|---|---|
| Capture Interface | Npcap Loopback |
| Capture Duration | 5 minutes |
| Packets Captured | 0 |

No packets were observed during the capture period. Wireshark
automatically closed the temporary capture file because no data
was recorded.

The absence of captured traffic provides a preliminary reference
point for subsequent analysis. However, this observation alone
does not confirm that the capture interface was functioning
correctly.

### 6.2 Loopback Capture Verification

Following the isolated baseline capture, a positive control test
was conducted to verify the functionality of the Npcap loopback
interface.

The following command was executed while Wireshark was capturing
traffic:

    ping -n 4 127.0.0.1

| Metric | Result |
|---|---|
| ICMP Echo Requests | 4 |
| ICMP Echo Replies | 4 |
| Total Packets Captured | 8 |
| Packet Loss | 0% |

## 7. Observations and Limitations

The disconnected network adapter, unsuccessful ICMP transmissions and failed DNS queries provide evidence that external network connectivity was unavailable during testing.

This represents a change from the connected baseline documented in Section 10, where external TLS and NTP communications were observed.

These tests assess external network connectivity at the time of testing. They do not independently establish complete virtual machine containment or verify the status of host integration features.

## Snort Detection Validation

Following the successful capture of loopback traffic, an offline
Snort detection test was conducted using the independently
generated PCAP file.

A custom ICMP detection rule was implemented within local.rules.

    alert icmp any any -> any any (msg:"ICMP Test"; sid:1000001; rev:1;)

Initial testing identified eight ICMP packets but generated zero
alerts. Checksum validation was subsequently disabled for offline
analysis using the -k none parameter.

The repeated test successfully generated eight alerts,
corresponding to four ICMP echo requests and four echo replies.

| Metric | Result |
|---|---|
| Packets analysed | 8 |
| Alerts generated | 8 |
| Detection rate | 100% |

This confirmed that Snort could successfully process locally
captured traffic and generate alerts using custom detection rules.

Further testing is required to evaluate botnet-specific detection
capabilities and false positive rates.

## 8. Supporting Evidence

- [Windows Server Network Isolation](54-windows-server-network-isolation.png)
- [External ICMP Connectivity Test](55-windows-server-external-icmp.png)
- [External DNS Resolution Test](56-windows-server-external-dns.png)
- [Isolated Network Traffic Baseline](57-windows-server-isolated-baseline.png)
- [Loopback Capture Verification](58-windows-server-loopback-verification.png)
- [Snort ICMP Detection Validation](59-snort-icmp-validation.png)
