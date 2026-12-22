# 04 – Baseline Network Traffic Analysis

## 1. Objective

The objective of this experiment was to establish a
baseline of network activity across both virtual
machines prior to conducting botnet analysis.

Establishing a baseline allows existing background
communications to be distinguished from traffic
generated during subsequent experiments, reducing
the likelihood of incorrect attribution.

## 2. Experimental Methodology

Wireshark was used to capture network traffic on
both virtual machines during periods of inactivity.

No deliberate user-generated network activity was
introduced during the baseline captures. The supplied
bot and controller applications were not running.

The following analysis techniques were employed:

- Packet inspection
- Protocol Hierarchy statistics
- TCP stream reconstruction
- Source and destination address identification
- TCP connection and retransmission analysis

Two separate capture files were retained for
subsequent investigation and comparative analysis.

| Host | Capture File |
|------|--------------|
| Ubuntu | 01-baseline-traffic.pcapng |
| Windows | 02-windows-baseline.pcapng |

## 3. Baseline Results

| Metric | Ubuntu | Windows |
|--------|--------|---------|
| Total packets | 23 | 53 |
| Total bytes | 3,068 | 3,833 |
| First-to-last packet interval | 157.81 s | 280.90 s |
| IPv4 | 19 | 42 |
| IPv6 | 0 | 1 |
| TCP | 9 | 17 |
| UDP | 10 | 25 |
| DNS | 8 | 22 |
| ARP | 4 | 10 |
| NTP | 2 | 0 |
| HTTP | 2 | 0 |
| NetBIOS Name Service | 0 | 3 |
| ICMPv6 | 0 | 1 |
| TCP ports 5000–5010 | 0 | 0 |

Protocol counts overlap because individual packets
may contain multiple protocol layers.

## 4. Ubuntu Baseline Analysis

The Ubuntu baseline capture contained 23 packets,
totalling 3,068 bytes. Background communications
included DNS, ARP, NTP and HTTP traffic.

DNS activity accounted for 34.8% of captured
packets, while TCP accounted for 39.1%.

### 4.1 HTTP Stream Analysis

Wireshark's Follow TCP Stream functionality was
used to examine TCP stream 0.

The following communication was identified:

| Parameter | Observed Value |
|-----------|----------------|
| Source IP | 192.168.10.7 |
| Destination IP | 91.189.91.59 |
| Source Port | 57780 |
| Destination Port | 80 |
| HTTP Method | GET |
| Host | connectivity-check.ubuntu.com |
| HTTP Response | 204 No Content |

The HTTP response contained the following header:

    x-networkmanager-status: online

The exchange was consistent with Ubuntu's automatic
network connectivity verification.

This finding demonstrates the importance of examining
application-layer communications before classifying
external network connections as suspicious.

## 5. Windows Baseline Analysis

The Windows baseline capture contained 53 packets,
totalling 3,833 bytes.

DNS represented 41.5% of captured packets. Additional
traffic included TCP, ARP, NetBIOS Name Service and
ICMPv6 communications.

### 5.1 TCP Connection Analysis

The following Wireshark display filter was applied
to investigate repeated connection attempts:

    tcp.port == 1688

Six external destination addresses were identified.

| Destination IP | Destination Port | SYN Packets Including Retransmissions |
|----------------|------------------|--------------------------------------|
| 104.21.70.70 | 1688 | 2 |
| 23.226.136.46 | 1688 | 3 |
| 107.173.230.24 | 1688 | 3 |
| 154.37.154.145 | 1688 | 3 |
| 106.55.134.25 | 1688 | 3 |
| 70.37.61.117 | 1688 | 3 |

All 17 TCP packets consisted of outbound SYN packets,
including retransmissions. No completed TCP handshake
was observed within the capture.

The originating process and exact purpose of these
connection attempts were not independently verified.

However, their presence within the baseline capture
establishes that this activity existed before the
coursework botnet experiment.

## 6. Comparative Analysis

Both operating systems generated background network
traffic during periods of inactivity.

The Ubuntu capture included an identifiable HTTP
connectivity check, while the Windows capture
contained repeated TCP connection attempts towards
multiple external destinations.

Neither capture contained TCP traffic involving
ports 5000–5010, which are identified within the
coursework brief as the expected communication
port range.

This observation provides a useful reference for
subsequent experimental comparisons and IDS rule
evaluation.

## 7. Limitations

The baseline captures represent limited observation
periods and cannot account for every background
process or scheduled network activity.

As the observation periods differed, direct
comparisons of raw packet counts should be
interpreted cautiously.

The presence of external network communications
also demonstrates that complete external isolation
had not been established at the time of capture.

Further experimental testing is required to
distinguish newly observed behaviour from existing
background activity.

## 8. Supporting Evidence

- [Ubuntu baseline traffic](17-baseline-traffic.png)
- [Ubuntu protocol hierarchy](18-baseline-protocols.png)
- [Ubuntu HTTP stream analysis](19-baseline-http-stream.png)
- [Windows baseline traffic](20-windows-baseline-traffic.png)
- [Windows protocol hierarchy](21-windows-baseline-protocols.png)
- [Windows TCP connection analysis](22-windows-baseline-tcp.png)
