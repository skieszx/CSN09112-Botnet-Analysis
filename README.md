# Botnet Analysis and Intrusion Detection

**Module:** CSN09112  
**University:** Edinburgh Napier University  
**Matriculation Number:** 40690959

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

Two virtualised environments were used during the investigation.

### Original Environment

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

### Replacement Environment

| Technology | Version / Environment |
|------------|-----------------------|
| Virtualisation Platform | Oracle VirtualBox |
| Operating System | Windows Server 2022 Standard Evaluation |
| Snort | 2.9.20 |
| Wireshark | 5.0.1 |
| Npcap | 1.89 |
| Firewall | Windows Defender Firewall |
| Network Configuration | Standalone isolated environment |

Following the loss of access to the original Apporto infrastructure on 23 December 2026, a replacement virtualised environment was established to continue the investigation.

Sections 01–08 document the original environment. Sections 09–17 document the replacement environment and subsequent experimental investigation.

## Coursework Progress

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
- [x] Verify replacement environment isolation
- [x] Establish replacement host and network baseline
- [x] Validate offline Snort alert generation
- [x] Conduct initial dynamic analysis
- [x] Independently capture bot and controller communications
- [x] Analyse TCP connections and communication patterns
- [x] Identify application-layer requests and responses
- [x] Identify preliminary detection indicators
- [x] Conduct static analysis
- [x] Calculate executable SHA-256 hashes
- [x] Examine executable metadata and digital signatures
- [x] Identify executable format and assembly characteristics
- [x] Conduct targeted embedded string analysis
- [x] Validate string analysis using a positive control experiment
- [x] Compare initial static and dynamic analysis findings
- [x] Investigate application-layer message representation
- [x] Verify application payload structure and message termination
- [x] Verify TCP connection attempts and reset behaviour
- [x] Analyse application response timings
- [x] Corroborate initial dynamic analysis findings
- [ ] Establish underlying message transformation mechanism
- [x] Develop custom Snort detection rules
- [x] Implement port-based detection
- [x] Implement content-based detection
- [x] Implement regular expression detection
- [x] Validate custom Snort configuration
- [x] Test detection rules against experimental traffic
- [x] Evaluate detection rules against baseline traffic
- [x] Conduct controlled false-positive testing
- [x] Identify limitations of initial detection rules
- [x] Implement frequency-based detection refinement
- [x] Validate refined detection configuration
- [x] Retest refined rules against experimental and benign traffic
- [x] Conduct comparative detection evaluation
- [x] Evaluate detection limitations and sensitivity trade-offs
- [x] Examine existing Windows Defender Firewall configuration
- [x] Design and implement outbound firewall restrictions
- [x] Verify effective firewall policy
- [x] Conduct controlled firewall connectivity testing
- [x] Evaluate loopback enforcement limitations
- [x] Compare detection and prevention mechanisms
- [x] Identify potential mitigation improvements
- [x] Complete literature review
- [x] Finalise coursework report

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
| [09 – Replacement Environment](09-Replacement-Environment/) | Standalone Windows Server deployment, analysis tool installation and Snort configuration validation |
| [10 – Replacement Baseline](10-Replacement-Baseline/) | Windows Server process, service, network endpoint and baseline traffic analysis |
| [11 – Replacement Isolation and Baseline](11-Replacement-Isolation-and-Baseline/) | Verification of external network isolation, isolated loopback traffic baseline and Snort alert validation |
| [12 – Dynamic Analysis](12-Dynamic-Analysis/) | Independent packet capture, TCP conversation analysis, application-layer communications, process correlation and identification of potential detection indicators |
| [13 – Static Analysis](13-Static-Analysis/) | SHA-256 hashing, executable metadata, digital signature verification, .NET assembly identification and embedded string analysis |
| [14 – Behavioural Verification](14-Behavioural-Verification/) | Application-layer message analysis, hexadecimal representation, connection behaviour, response timing and verification of dynamic findings |
| [15 – Snort Detection Rules](15-Snort-Detection-Rules/) | Development, implementation and validation of five custom Snort detection signatures using independently captured experimental traffic |
| [16 – Detection Evaluation](16-Detection-Evaluation/) | Controlled false-positive testing, frequency-based rule refinement, comparative alert analysis and evaluation of detection limitations |
| [17 – Firewall Implementation and Evaluation](17-Firewall-Implementation-and-Evaluation/) | Outbound firewall restriction implementation, effective policy verification, controlled connectivity testing and evaluation of loopback enforcement limitations |

## Disclaimer

All experimental activities were undertaken for authorised academic and defensive cybersecurity research purposes within controlled virtualised environments.

The repository contains experimental documentation, packet captures, detection signatures and supporting evidence. The supplied coursework executables have been excluded from the repository.
