# 01 – Testbed Infrastructure

## 1. Overview

The virtualised testbed was established using the
university-provided Apporto environment and GNS3.

The network consists of three network segments (WAN,
LAN and DMZ), interconnected through a pfSense firewall.
This provides a segmented environment for investigating
network communications and evaluating intrusion detection
capabilities.

The network architecture follows the Apporto-specific
reference topology provided in the coursework brief,
with the Ubuntu host positioned within the private LAN
and the Windows 7 host positioned within the DMZ.

## 2. Network Configuration

| Device | IPv4 Address | Network |
|--------|-------------|---------|
| Ubuntu 22.04.5 LTS | 192.168.10.7/24 | LAN |
| Windows 7 | 192.168.11.7/24 | DMZ |
| pfSense WAN (em0) | 192.168.122.145/24 | WAN |
| pfSense LAN (em1) | 192.168.10.254/24 | LAN |
| pfSense OPT1 (em2) | 192.168.11.254/24 | DMZ |

Firewall version: pfSense 2.7.2-RELEASE.

## 3. Initial Configuration Issue

During the initial inspection, the Ubuntu network
interface (ens5) was operational but had not obtained
an IPv4 address. Additionally, no default route was
present in the routing table.

A static IPv4 address and default gateway were manually
assigned in accordance with the laboratory addressing
scheme. These changes were applied temporarily for
the current session.

## 4. Connectivity Verification

Connectivity between the Ubuntu host and the pfSense
LAN interface was verified using ICMP echo requests.

| Metric | Result |
|--------|--------|
| Packets transmitted | 4 |
| Packets received | 4 |
| Packet loss | 0% |
| Average latency | 0.814 ms |

The results confirmed successful communication between
Ubuntu and its default gateway. Inter-network connectivity
and firewall restrictions require further verification.

## 5. Supporting Evidence

- [Network topology](01-network-topology.png)
- [pfSense configuration](02-pfsense-configuration.png)
- [Initial Ubuntu configuration](03-ubuntu-initial-configuration.png)
- [Ubuntu network configuration](04-ubuntu-network-configuration.png.png)
- [Windows configuration](05-windows-configuration.png)
