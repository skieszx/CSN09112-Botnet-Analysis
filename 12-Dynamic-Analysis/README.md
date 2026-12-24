# 12 - Dynamic Analysis

## Objective

The objective of this investigation was to examine the runtime behaviour of the supplied bot agent and controller, identify network connections, investigate potential reconnaissance activity and analyse application-layer communications.

The investigation also aimed to establish behavioural indicators that could inform the subsequent development of a Snort-based intrusion detection system.

## Experimental Environment

| Component | Configuration |
|---|---|
| Virtualisation platform | Oracle VirtualBox |
| Operating system | Windows Server 2022 Standard Evaluation |
| Architecture | Standalone |
| Bot version | 9.0 |
| Controller version | 9.0 |
| Network analysis tool | Wireshark 5.0.1 |
| Capture interface | Npcap Loopback Adapter |
| Communication address | 127.0.0.1 |
| IDS software | Snort 2.9.20 |
| Investigation date | 24 December 2026 |

The standalone configuration was adopted following the loss of access to the original virtualised infrastructure.

The coursework specification permits a single-machine configuration where separate Windows and Linux instances cannot be established.

## 1. Pre-execution Host Analysis

Before application execution, the existing TCP listening ports were examined to establish a reference point for identifying subsequent network activity.

The following command was used:

```cmd
netstat -ano | findstr LISTENING
```

Process ownership was subsequently investigated using tasklist and the associated process identifiers.

### Baseline Listening Ports

| TCP Port | PID | Process | Associated Service |
|---|---|---|---|
| 135 | 964 | svchost.exe | RpcEptMapper, RpcSs |
| 445 | 4 | System | N/A |
| 5985 | 4 | System | N/A |
| 47001 | 4 | System | N/A |
| 49664 | 740 | lsass.exe | KeyIso, SamSs |
| 49665 | 588 | wininit.exe | N/A |
| 49666 | 1152 | svchost.exe | EventLog |
| 49667 | 1576 | svchost.exe | Schedule |
| 49668 | 2364 | spoolsv.exe | Spooler |
| 49669 | 724 | services.exe | N/A |

Ten unique TCP listening ports were identified across IPv4 and IPv6.

The observed processes were consistent with existing Windows system services. TCP ports 5000, 5001 and 5002 were absent from the initial listening-port baseline.

This provided a reference against which network activity associated with the coursework applications could be compared.

## 2. Application Execution

The supplied bot agent and controller were observed operating within the standalone Windows Server environment.

Both applications identified themselves as Version 9.0, corresponding to the 2026/2027 coursework release.

The bot displayed an identification number and subsequently returned control to the command prompt.

The execution screenshot established the presence of both applications. Network communication was independently verified through packet capture analysis.

## 3. Network Traffic Acquisition

Wireshark was used to capture communications through the Npcap Loopback Adapter.

The following capture was independently generated during the investigation:

`07-botnet-analysis.pcapng`

The capture was retained to support subsequent packet analysis, investigation reproducibility and offline IDS testing.

### Capture Integrity

The SHA-256 hash of the original capture was calculated to provide an integrity reference.

```text
677c57b858a6b761d6b9b8599334ece204e5aa3c832d171449def00361164633
```

### Capture Statistics

| Metric | Result |
|---|---:|
| Total packets | 39 |
| Total captured bytes | 1,979 |
| IPv4 packets | 39 |
| TCP packets | 39 |
| TCP traffic proportion | 100% |
| TCP conversations | 12 |
| Unique IPv4 addresses | 1 |
| Application data packets | 4 |
| Application payload bytes | 95 |
| Application data packet proportion | 10.3% |
| Application data byte proportion | 4.8% |
| First-to-last packet duration | 10.323 seconds |

The recorded traffic was exclusively TCP over IPv4.

The first-to-last packet duration represents the period between the first and final recorded packets. It does not represent the complete monitoring period.

## 4. Protocol Hierarchy Analysis

Wireshark Protocol Hierarchy Statistics were examined to identify the protocols present within the capture.

| Protocol | Packets | Percentage |
|---|---:|---:|
| Null/Loopback | 39 | 100% |
| IPv4 | 39 | 100% |
| TCP | 39 | 100% |
| Application Data | 4 | 10.3% |

No UDP, DNS, HTTP or ICMP traffic was identified within the supplied experimental capture.

Only four packets contained application-layer payloads. The remaining packets consisted of TCP control traffic, including connection establishment, acknowledgements, resets and connection termination.

This demonstrates the importance of distinguishing transport-layer communication from application-layer behaviour.

## 5. Endpoint Analysis

Wireshark Endpoint Statistics identified a single IPv4 address.

| Address | Transmitted Packets | Received Packets |
|---|---:|---:|
| 127.0.0.1 | 39 | 39 |

The use of the loopback interface resulted in both communicating applications sharing the same IPv4 address.

Consequently, TCP port numbers and stream identifiers were required to distinguish individual conversations and communication directions.

The endpoint statistics displayed 78 combined packet observations because each captured packet was associated with the same transmitting and receiving IPv4 endpoint.

The actual capture contained 39 individual packets.

## 6. Connection Attempt Analysis

Inspection of the packet sequence identified repeated TCP connection attempts across sequential destination ports.

| Destination Port | Observed Attempts | Outcome |
|---|---:|---|
| 5000 | 5 | Reset responses |
| 5001 | 5 | Reset responses |
| 5002 | 2 | Successful handshakes |

### Packets 1–10

Five TCP SYN packets were observed targeting destination port 5000.

Each attempt received a TCP RST/ACK response without completing a three-way handshake.

### Packets 11–20

A similar pattern was observed targeting destination port 5001.

Five connection attempts were recorded, each receiving a reset response.

### Packets 21–26

Two successful TCP three-way handshakes were subsequently observed involving destination port 5002.

### Interpretation

The sequential progression between destination ports is consistent with local service discovery or port probing behaviour.

The repeated attempts may also reflect application connection retries.

The available evidence does not conclusively establish the application's internal decision-making process. No scanning of additional network hosts was observed within this capture.

## 7. TCP Conversation Analysis

Wireshark identified 12 TCP conversations.

Ten conversations consisted of unsuccessful connection attempts involving two packets each.

The remaining two conversations completed TCP connection establishment.

| Stream ID | Source Port | Destination Port | Packets | Bytes | Duration |
|---|---:|---:|---:|---:|---:|
| 10 | 49840 | 5002 | 4 | 200 | 6.192498 s |
| 11 | 49841 | 5002 | 15 | 779 | 6.173545 s |

Stream 10 completed connection establishment but contained no application-layer payload.

Stream 11 contained bidirectional application-layer communications and was selected for further investigation.

## 8. Traffic Filtering

Wireshark display filters can be used to isolate specific characteristics of the recorded traffic.

### TCP Traffic

```wireshark
tcp
```

### Initial Connection Attempts

```wireshark
tcp.flags.syn == 1 && tcp.flags.ack == 0
```

### TCP Reset Responses

```wireshark
tcp.flags.reset == 1
```

### Application-Layer Data

```wireshark
tcp.len > 0
```

### Relevant TCP Conversation

```wireshark
tcp.stream eq 11
```

The application-layer data filter isolates the four packets containing payloads, allowing the communication contents to be examined independently of TCP control traffic.

## 9. Application-Layer Communication Analysis

Wireshark's Follow TCP Stream functionality was used to reconstruct the application-layer conversation associated with Stream 11.

Four distinct messages were identified.

| Packet | Source Port | Destination Port | Payload Size | Classification |
|---|---:|---:|---:|---|
| 27 | 49841 | 5002 | 17 bytes | Initial request |
| 29 | 5002 | 49841 | 28 bytes | Initial response |
| 31 | 49841 | 5002 | 8 bytes | Secondary request |
| 33 | 5002 | 49841 | 42 bytes | Secondary response |

### Observed Messages

| Packet | Captured Application Data |
|---|---|
| 27 | `isthisit 212503` |
| 29 | `Thanks. Here it is ... FOX` |
| 31 | `showit` |
| 33 | `6f63ef37e30948de2a04608595d65fa8a16df979` |

The reconstructed conversation demonstrated a request-response pattern containing both human-readable messages and a hexadecimal-looking value.

The first request contained a numerical component, while the corresponding response contained the readable value FOX.

A subsequent request produced a 40-character hexadecimal-looking response.

The purpose of these values and the underlying transformation mechanism require further investigation.

The appearance of hexadecimal characters alone is insufficient to establish whether the response represents encrypted information, a cryptographic digest or another data representation.

### Message Structure

Inspection of the recorded payload bytes established that all four application messages ended with carriage return and line feed characters.

These were represented as:

```text
0D 0A
```

The consistent message termination provides an additional characteristic for subsequent application-layer analysis and detection evaluation.

## 10. Individual Packet Examination

Packet 27 was selected for detailed examination because it contained the first application-layer request within Stream 11.

| Attribute | Observed Value |
|---|---|
| Frame number | 27 |
| Relative timestamp | 7.2148069 seconds |
| Frame length | 61 bytes |
| Network protocol | IPv4 |
| Transport protocol | TCP |
| Source address | 127.0.0.1 |
| Destination address | 127.0.0.1 |
| Source port | 49841 |
| Destination port | 5002 |
| TCP flags | PSH, ACK |
| IPv4 TTL | 128 |
| TCP payload length | 17 bytes |

The hexadecimal representation of the captured payload was:

```text
69 73 74 68 69 73 69 74 20 32 31 32 35 30 33 0D 0A
```

The payload corresponded to the readable initial request followed by two message termination bytes.

The packet-level examination corroborated the application data displayed within the reconstructed TCP stream.

## 11. Host Activity and Process Correlation

The PCAPNG capture contained process metadata identifying both coursework applications.

| Executable | Recorded PID |
|---|---:|
| b.exe | 3356 |
| c.exe | 756 |

These process identifiers were obtained from the process information embedded within the capture.

The metadata provides additional evidence linking the observed network communications with the coursework executables.

The process identifiers are specific to the recorded experiment and may differ between executions.

Further host-based investigation would be required to establish filesystem modifications, registry changes, resource consumption or persistence mechanisms.

## 12. Communication Timing Analysis

A Wireshark I/O graph was generated using 100-millisecond intervals.

The graph demonstrated several distinct phases of network activity.

| Approximate Time | Observed Activity |
|---|---|
| 0.0–2.1 seconds | Initial unsuccessful connection attempts |
| 2.1–4.1 seconds | Further unsuccessful connection attempts |
| 4.1 seconds | Successful TCP connection establishment |
| 7.2 seconds | Initial application-layer exchange |
| 10.3 seconds | Secondary exchange and connection termination |

Repeated connection attempts occurred at approximately half-second intervals during the initial phase.

The highest observed traffic concentration reached eight packets within a single 100-millisecond interval at approximately 4.1 seconds.

Further traffic bursts occurred at approximately 7.2 and 10.3 seconds.

### Application Response Timing

| Request Packet | Response Packet | Approximate Response Time |
|---|---|---:|
| 27 | 29 | 45.32 ms |
| 31 | 33 | 15.84 ms |

These response times were calculated using the relative timestamps of the application-layer packets.

The observed timing suggests distinct communication phases. Additional experimental observations would be required to establish whether these intervals are reproducible.

## 13. Connection Termination

Packets 35–38 demonstrated a graceful TCP connection termination involving Stream 11.

The observed sequence consisted of FIN/ACK and acknowledgement packets exchanged between the communicating endpoints.

Packet 39 contained a TCP reset associated with Stream 10.

These observations demonstrate that the two established connections terminated differently.

## 14. Comparison Against Isolated Baseline

The experimental capture was compared against the previously established idle loopback baseline.

| Observation | Idle Loopback Baseline | Experimental Capture |
|---|---|---|
| Recorded packets | 0 | 39 |
| TCP conversations | 0 | 12 |
| Application data packets | 0 | 4 |
| Application payload bytes | 0 | 95 |
| Sequential connection attempts | Not observed | Observed |
| Bidirectional application data | Not observed | Observed |
| TCP reset activity | Not observed | Observed |

The controlled ICMP validation experiment was excluded from the idle baseline comparison because it contained deliberately generated diagnostic traffic.

The comparison demonstrates a measurable difference between the idle environment and the experimental capture.

However, the limited baseline and single experimental capture restrict the extent to which these characteristics can be generalised.

## 15. Potential Detection Indicators

The following observed characteristics were identified for consideration during subsequent IDS development.

| Indicator | Detection Consideration |
|---|---|
| Sequential connection attempts | Potential service discovery behaviour |
| Repeated TCP resets | Unsuccessful connection activity |
| Destination port characteristics | Initial traffic identification |
| Readable application messages | Content-based detection |
| Consistent message termination | Application protocol characteristics |
| Bidirectional exchanges | Request-response correlation |
| Communication timing | Behavioural analysis |

Port-based detection alone may generate false positives where legitimate applications utilise the same destination ports.

Content-based detection may provide greater specificity, although changes to application messages could reduce detection effectiveness.

Combining multiple independently observed characteristics may improve detection accuracy.

These hypotheses will require evaluation through subsequent Snort rule development and testing.

## 16. Limitations

The investigation was conducted within a standalone virtualised environment using loopback communications.

Consequently, the experiment could not establish behaviour across separate physical hosts, routed network boundaries or external firewall infrastructure.

The experimental capture contained only one application-layer conversation. Additional observations would be required to determine whether the identified messages, timing characteristics and connection patterns remain consistent across executions.

The investigation also did not establish the complete internal functionality of the supplied executables.

Static analysis will be used to investigate whether the executable contents corroborate the observed dynamic behaviour.

## 17. Conclusion

The dynamic investigation identified repeated TCP connection attempts, two successful TCP handshakes and a bidirectional application-layer conversation.

A total of 39 packets were recorded, including four application-layer messages containing 95 bytes of payload data.

The investigation identified readable application messages, a hexadecimal-looking response and distinct communication phases.

These findings provide an evidence-based foundation for subsequent static analysis, behavioural verification and Snort detection rule development.

## Supporting Evidence

### Host and Execution Evidence

- [60 - Isolated Listening Ports](60-isolated-listening-ports.png)
- [61 - Isolated Port and Process Mapping](61-isolated-port-process-mapping.png)
- [62 - Loopback Application Execution](62-loopback-execution.webp)

### Network Analysis Evidence

- [63 - Wireshark Packet Capture](63-wireshark-capture.webp)
- [64 - Protocol Hierarchy](64-protocol-hierarchy.png)
- [65 - TCP Conversations](65-tcp-conversations.png)
- [66 - IPv4 Endpoints](66-ipv4-endpoints.png)
- [67 - TCP Stream Analysis](67-tcp-stream-analysis.png)
- [68 - Individual Packet Examination](68-packet-details.png)
- [69 - Communication I/O Graph](69-io-graph.png)

### Original Capture

- [Independent Dynamic Analysis Capture](07-botnet-analysis.pcapng)
