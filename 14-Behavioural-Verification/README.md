# 14 - Behavioural Verification and Message Analysis

## Objective

The objective of this investigation was to verify the behavioural findings established during dynamic analysis and examine the structure of the recorded application-layer communications.

The investigation focused on isolating application payloads, examining hexadecimal representations, identifying message boundaries, validating communication timings and quantifying TCP connection behaviour.

The original independently captured network traffic was retained throughout the investigation.

## 1. Experimental Methodology

Further analysis was conducted using the previously acquired packet capture.

| Attribute | Configuration |
|---|---|
| Capture file | 07-botnet-analysis.pcapng |
| Analysis software | Wireshark |
| Capture interface | Npcap Loopback Adapter |
| Total captured packets | 39 |
| Transport protocol | TCP |
| Communication address | 127.0.0.1 |

Wireshark display filters were applied to isolate individual characteristics of the recorded traffic.

The resulting observations were compared against the findings documented during Sections 12 and 13.

## 2. Application Payload Isolation

The following Wireshark display filter was applied to identify TCP packets containing application-layer payloads.

```wireshark
tcp.len > 0
```

The filter isolated four packets from the original 39 captured packets.

| Packet | Relative Time (s) | Source Port | Destination Port | Payload |
|---|---:|---:|---:|---:|
| 27 | 7.214807 | 49841 | 5002 | 17 bytes |
| 29 | 7.260126 | 5002 | 49841 | 28 bytes |
| 31 | 10.281066 | 49841 | 5002 | 8 bytes |
| 33 | 10.296904 | 5002 | 49841 | 42 bytes |

### Results

| Metric | Result |
|---|---:|
| Total captured packets | 39 |
| Application data packets | 4 |
| Packets without application data | 35 |
| Application data packet percentage | 10.26% |
| Total application payload | 95 bytes |

The remaining 35 packets contained no TCP application payload and were associated with transport-layer activity.

Filtering the recorded traffic allowed the application messages to be investigated independently of connection establishment, acknowledgements and connection termination.

The results were consistent with the protocol hierarchy statistics obtained during the initial dynamic investigation.

## 3. Hexadecimal Stream Analysis

TCP Stream 11 was reconstructed using Wireshark's Follow TCP Stream functionality.

The hexadecimal representation was examined alongside the corresponding ASCII output.

Four distinct application messages were identified.

| Packet | Application Content | Payload Size |
|---|---|---:|
| 27 | `isthisit 212503` | 17 bytes |
| 29 | `Thanks. Here it is ... FOX` | 28 bytes |
| 31 | `showit` | 8 bytes |
| 33 | `6f63ef37e30948de2a04608595d65fa8a16df979` | 42 bytes |

The recorded communication demonstrated two request-response exchanges.

Both directions contained readable ASCII characters, allowing the message structure to be examined directly through packet inspection.

## 4. Message Boundary Identification

Examination of the hexadecimal stream identified a consistent two-byte sequence at the end of each recorded message.

```text
0D 0A
```

These hexadecimal values correspond to the ASCII carriage return and line feed characters.

| Hexadecimal | Decimal | Character |
|---|---:|---|
| 0D | 13 | Carriage Return |
| 0A | 10 | Line Feed |

All four recorded application messages contained this sequence.

### Message Structure

| Packet | Content Bytes | Terminator Bytes | Total Bytes |
|---|---:|---:|---:|
| 27 | 15 | 2 | 17 |
| 29 | 26 | 2 | 28 |
| 31 | 6 | 2 | 8 |
| 33 | 40 | 2 | 42 |
| Total | 87 | 8 | 95 |

The consistent CRLF termination suggests that the observed application protocol uses line-oriented message boundaries.

Although this characteristic was present throughout the captured conversation, additional observations would be required to establish whether it is consistent across all application communications.

## 5. Final Response Payload Analysis

The final application response was examined individually using the following display filter.

```wireshark
frame.number == 33
```

### Packet Characteristics

| Attribute | Value |
|---|---|
| Frame number | 33 |
| Frame length | 86 bytes |
| TCP payload length | 42 bytes |
| Source address | 127.0.0.1 |
| Destination address | 127.0.0.1 |
| Source port | 5002 |
| Destination port | 49841 |
| TCP stream | 11 |
| TCP flags | PSH, ACK |
| Content length | 40 characters |
| Message terminator | CRLF |

### Observed Response

```text
6f63ef37e30948de2a04608595d65fa8a16df979
```

The response consisted of 40 hexadecimal characters followed by a two-byte CRLF terminator.

Each hexadecimal character was transmitted as an individual ASCII character.

If interpreted as hexadecimal data, the 40-character representation corresponds to 20 bytes or 160 bits.

However, the observed length and character distribution are insufficient to establish the underlying transformation algorithm or original information.

The presence of hexadecimal characters should therefore be distinguished from confirmed encryption.

### Comparison Against Static Analysis

The previous static investigation failed to identify the selected readable communication strings within either executable using the tested plaintext representations.

The successful positive control experiment demonstrated that known embedded metadata could be recovered using the same search methodology.

These findings indicate that network traffic analysis revealed information that was unavailable through the targeted static string searches.

The underlying method of message construction remains unverified.

## 6. Communication Timing Verification

Application-layer response times were calculated using the relative packet timestamps recorded within Wireshark.

| Request | Response | Response Time |
|---|---|---:|
| Packet 27 | Packet 29 | 45.32 ms |
| Packet 31 | Packet 33 | 15.84 ms |

The interval between the initial response and the subsequent request was approximately 3.02 seconds.

The observed request-response timings demonstrate that the application exchanged information during two distinct communication events.

The limited number of recorded exchanges prevents reliable conclusions regarding periodic communication or repeatable timing behaviour.

## 7. TCP Connection Attempt Verification

Initial TCP connection attempts were isolated using the following Wireshark display filter.

```wireshark
tcp.flags.syn == 1 && tcp.flags.ack == 0
```

The filter identified 12 initial SYN packets.

| Source Port | Destination Port | SYN Packets |
|---|---|---:|
| 49838 | 5000 | 5 |
| 49839 | 5001 | 5 |
| 49840 | 5002 | 1 |
| 49841 | 5002 | 1 |
| Total | | 12 |

The first two destination ports received repeated connection attempts at approximately 500-millisecond intervals within each port group.

The sequential progression between destination ports was consistent with local service discovery or connection retry behaviour.

The observed activity was confined to the loopback address. The capture therefore provides no evidence of reconnaissance against additional network hosts.

## 8. TCP Reset Verification

The following Wireshark display filter was applied to isolate TCP reset packets.

```wireshark
tcp.flags.reset == 1
```

Eleven TCP reset packets were identified.

| Source Port | Destination Port | Reset Packets |
|---|---|---:|
| 5000 | 49838 | 5 |
| 5001 | 49839 | 5 |
| 49840 | 5002 | 1 |
| Total | | 11 |

Ten reset packets corresponded to unsuccessful connection attempts.

The remaining reset occurred within Stream 10 following successful connection establishment.

This distinction demonstrates that TCP reset packets may occur during different stages of a connection lifecycle.

Consequently, reset packet counts alone are insufficient to establish the number of unsuccessful connection attempts.

## 9. Connection Outcome Evaluation

The initial connection attempts were compared against the corresponding TCP handshake and reset responses.

| Connection Outcome | Count | Percentage |
|---|---:|---:|
| Successful handshakes | 2 | 16.67% |
| Unsuccessful attempts | 10 | 83.33% |
| Total attempts | 12 | 100% |

The majority of observed connection attempts were unsuccessful.

Both successful TCP handshakes involved the same destination port, although only one established conversation subsequently contained application-layer payloads.

These observations support the existence of distinct connection discovery and application communication phases.

## 10. Verification of Previous Findings

The results were compared against the initial dynamic analysis findings.

| Investigation | Initial Finding | Verification Result |
|---|---|---|
| Application data packets | 4 | Confirmed |
| Application payload | 95 bytes | Confirmed |
| Initial connection attempts | 12 | Confirmed |
| Unsuccessful connections | 10 | Confirmed |
| Successful handshakes | 2 | Confirmed |
| Message termination | CRLF | Confirmed |
| Bidirectional communication | Present | Confirmed |
| Readable application messages | Present | Confirmed |
| Final response representation | Hexadecimal characters | Confirmed |
| Underlying transformation algorithm | Unknown | Unverified |

The additional filtering and packet-level investigation corroborated the principal observations established during dynamic analysis.

These results represent verification through alternative examination methods applied to the same experimental capture.

Independent experimental replication would be required to establish reproducibility across multiple executions.

## 11. Implications for Intrusion Detection

Several characteristics were identified that may support subsequent intrusion detection development.

| Observed Characteristic | Detection Consideration |
|---|---|
| Sequential connection attempts | Potential behavioural indicator |
| Repeated unsuccessful connections | Connection anomaly identification |
| Destination port usage | Preliminary traffic classification |
| Readable application messages | Content-based detection |
| Consistent message termination | Application protocol identification |
| Request-response relationships | Communication correlation |
| Payload length characteristics | Supplementary detection criteria |

Individual characteristics may also occur within legitimate network applications.

For example, repeated connection attempts can occur when legitimate services are temporarily unavailable.

Similarly, CRLF termination is widely used within legitimate application protocols.

Detection rules should therefore consider combinations of characteristics and be evaluated against background traffic to reduce false-positive alerts.

## 12. Experimental Limitations

The verification process was conducted against a single independently acquired packet capture.

Although alternative display filters and packet-level examination methods corroborated previous observations, these methods relied on the same underlying experimental dataset.

The investigation could not establish whether application messages, response values or communication intervals remain consistent between independent executions.

The standalone loopback architecture also prevented evaluation of communication behaviour across separate network segments.

The underlying purpose and transformation mechanism associated with the final hexadecimal response remain unverified.

## 13. Conclusion

Behavioural verification confirmed the presence of 12 initial TCP connection attempts, ten unsuccessful connection attempts, two successful TCP handshakes and four application-layer messages.

The recorded messages contained a combined payload of 95 bytes and consistently terminated with carriage return and line feed characters.

The investigation distinguished between unsuccessful connection attempts and resets associated with established connections.

The findings provide a documented basis for subsequent development and evaluation of Snort intrusion detection rules.

## Supporting Evidence

- [76 - Application Payload Isolation](76-application-payload-isolation.webp)
- [77 - Hexadecimal Stream Analysis](77-hexadecimal-stream-analysis.webp)
- [78 - Response Payload Analysis](78-response-payload-analysis.png)
- [79 - Connection Attempt Verification](79-connection-attempt-verification.webp)
- [80 - TCP Reset Verification](80-tcp-reset-verification.webp)

## Related Investigations

- [12 - Dynamic Analysis](../12-Dynamic-Analysis/)
- [13 - Static Analysis](../13-Static-Analysis/)
- [Original Experimental Capture](../12-Dynamic-Analysis/07-botnet-analysis.pcapng)
