# Botnet Analysis and Intrusion Detection

**Module:** CSN09112  
**University:** Edinburgh Napier University  
**Matriculation Number:** 40960959

## Project Overview

This repository documents the investigation of a supplied
botnet agent and controller within a virtualised testbed
environment. The investigation aims to identify botnet
behaviour, analyse network communications and develop a
Snort-based intrusion detection system.

## Objectives

- Establish a virtualised testbed using Apporto.
- Investigate botnet behaviour through dynamic analysis.
- Analyse network communications using Wireshark.
- Investigate host activity and network reconnaissance.
- Conduct static analysis to support dynamic findings.
- Develop and evaluate Snort detection signatures.
- Evaluate detection accuracy and false positives.
- Implement and evaluate defensive firewall rules.

## Experimental Environment

The following technologies were used to establish
the virtualised testbed.

| Technology | Version / Environment |
|------------|-----------------------|
| Virtualisation Platform | Apporto / GNS3 |
| Linux | Ubuntu 22.04.5 LTS |
| Windows | Windows 7 SP1 (64-bit) |
| Firewall | pfSense 2.7.2 |
| Snort (Ubuntu) | 2.9.15.1 |
| Snort (Windows) | 2.9.18.1 |
| Wireshark (Ubuntu) | 3.6.2 |
| Wireshark (Windows) | 3.4.9 |
| tcpdump | 4.99.1 |

## Project Progress

- [x] Initialise GitHub repository
- [x] Configure and document testbed infrastructure
- [x] Install and verify analysis tools
- [x] Validate initial Snort configuration on Ubuntu
- [x] Verify bidirectional ICMP connectivity
- [x] Document initial firewall configuration
- [x] Capture and analyse baseline network traffic
- [x] Verify external network isolation using ICMP and DNS tests
- [x] Establish experimental methodology
- [x] Capture and analyse isolated baseline traffic
- [x] Establish Windows and Ubuntu host activity baselines
- [x] Establish replacement virtualised analysis environment
- [x] Install and verify Windows-based analysis tools
- [x] Validate standalone Snort configuration
- [x] Establish replacement host and network baseline
- [x] Complete literature review
- [x] Verify replacement environment isolation
- [ ] Conduct dynamic analysis
- [ ] Analyse bot and controller network communications
- [ ] Conduct static analysis
- [ ] Develop Snort detection rules
- [ ] Test and refine detection rules
- [ ] Implement and evaluate firewall restrictions
- [ ] Finalise coursework report

## Documentation

Experimental procedures, screenshots, observations
and evaluation results are organised into the
following directories.

| Section | Description |
|---------|-------------|
| [01 – Infrastructure](01-Infrastructure/) | Network topology, host configuration and connectivity verification |
| [02 – Analysis Tools](02-Analysis-Tools/) | Software inventory, Snort installation and configuration validation |
| [03 – Network Baseline](03-Network-Baseline/) | Bidirectional connectivity testing and initial pfSense firewall rule analysis |
| [04 – Baseline Traffic](04-Baseline-Traffic/) | Comparative analysis of background network activity across Ubuntu and Windows |
| [05 – Network Isolation](05-Network-Isolation/) | External network isolation and verification of internal connectivity |
| [06 – Experimental Methodology](06-Experimental-Methodology/) | Experimental design, repeatability, evidence collection and evaluation criteria |
| [07 – Isolated Baseline](07-Isolated-Baseline/) | Comparative analysis of background network activity following external network isolation |
| [08 – Host Activity Baseline](08-Host-Activity-Baseline/) | Analysis of existing processes, network sockets, running services and resource utilisation |
| 09 – Replacement Environment | Standalone Windows Server deployment, analysis tool installation and Snort configuration validation |
| 10 – Replacement Baseline | Windows Server process, service, network endpoint and baseline traffic analysis |
| 11 – Replacement Isolation and Baseline | Verification of external network isolation and collection of an isolated loopback traffic baseline |

## Disclaimer

All experimental activities are undertaken within an
authorised university laboratory environment for academic
and defensive cybersecurity research purposes.
