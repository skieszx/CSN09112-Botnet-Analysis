# 16 - Detection Evaluation and Rule Refinement

## Objective

The objective of this investigation was to evaluate the effectiveness of the developed Snort Intrusion Detection System (IDS), investigate false-positive behaviour and determine whether detection rule refinement could improve specificity while maintaining application-layer detection capabilities.

The evaluation incorporated experimental botnet traffic, previously recorded background network activity and a controlled synthetic benign dataset.

## 1. Experimental Methodology

The original and refined detection configurations were evaluated against identical datasets to establish a consistent basis for comparison.

| Dataset | Packets | Purpose |
|---|---:|---|
| 07-botnet-analysis.pcapng | 39 | Experimental detection testing |
| 05-windows-server-baseline.pcap | 27 | Background traffic evaluation |
| 08-benign-test.pcap | 2 | Controlled false-positive testing |
| **Total** | **68** | **Combined evaluation dataset** |

The evaluation was conducted using Snort 2.9.20 within the standalone Windows Server 2022 environment.

The following experimental controls were maintained throughout testing.

- Identical packet captures for both detection configurations.
- Consistent Snort installation and inspection settings.
- Identical application-layer detection signatures.
- Separate configuration files for the original and refined detection systems.
- Consistent checksum validation settings.
- Preservation of the original experimental evidence.

Only the connection detection rule was modified during refinement, allowing the resulting changes in alert generation to be evaluated independently.

## 2. Background Traffic Evaluation

The original detection configuration was evaluated against the Windows Server background traffic capture previously acquired during Section 10.

The baseline dataset contained normal operating system and network activity recorded before the botnet investigation.

The recorded traffic included:

- Address Resolution Protocol (ARP).
- Internet Protocol Version 4 (IPv4).
- Internet Protocol Version 6 (IPv6).
- Domain Name System (DNS).
- Network Time Protocol (NTP).
- Transmission Control Protocol (TCP).
- Transport Layer Security (TLS).

The purpose of this experiment was to establish whether the custom detection rules generated alerts when processing legitimate background traffic.

### 2.1 Capture Compatibility Investigation

Initial attempts to process the original PCAPNG baseline capture resulted in zero packets being analysed by Snort.

Although zero alerts were reported, the absence of processed packets prevented the result from being considered a valid false-positive evaluation.

Further examination identified two network interface descriptions within the original capture.

| Interface | Recorded Packets |
|---|---:|
| Ethernet | 27 |
| Npcap Loopback Adapter | 0 |
| **Total** | **27** |

The presence of multiple link-layer encapsulation types was identified as a potential compatibility issue.

Since all recorded packets originated from the Ethernet interface, a separate PCAP copy was created using Wireshark's Editcap utility with Ethernet encapsulation explicitly specified.

```cmd
"C:\Program Files\Wireshark\editcap.exe" -F pcap -T ether "C:\Users\Administrator\Desktop\05-windows-server-baseline.pcapng" "C:\Users\Administrator\Desktop\05-windows-server-baseline.pcap"
```

The original PCAPNG file was preserved.

### 2.2 Converted Capture Verification

The converted capture was examined using the Capinfos utility.

```cmd
"C:\Program Files\Wireshark\capinfos.exe" -c -d "C:\Users\Administrator\Desktop\05-windows-server-baseline.pcap"
```

| Attribute | Original Capture | Converted Capture |
|---|---:|---:|
| Packet count | 27 | 27 |
| Captured packet bytes | 2,227 | 2,227 |
| File format | PCAPNG | PCAP |
| Snort packets analysed | 0 | 27 |

The converted capture retained the original packet count and total captured packet bytes.

Successful processing of the converted capture supported the initial suspicion of a capture-format compatibility issue.

### 2.3 Original Baseline Detection Results

The converted baseline capture was processed using the original detection configuration.

```cmd
C:\Snort\bin\snort.exe -c C:\Snort\etc\botnet.conf -r C:\Users\Administrator\Desktop\05-windows-server-baseline.pcap -A console -k none -K none > C:\Snort\log\baseline\baseline-results-pcap.txt 2>&1
```

| Metric | Result |
|---|---:|
| Packets received | 27 |
| Packets analysed | 27 |
| Packets dropped | 0 |
| Packets filtered | 0 |
| Alerts generated | 0 |
| Observed false positives | 0 |
| Packet processing coverage | 100% |

The original detection configuration generated no alerts against the recorded background traffic.

However, the limited sample size and absence of representative benign traffic within the monitored destination port range restricted the conclusions that could be drawn from this experiment.

An additional controlled evaluation was therefore conducted to investigate the specificity of the connection detection rule.

## 3. Controlled False-Positive Investigation

### 3.1 Experimental Design

A synthetic benign packet capture was created to determine whether legitimate connection attempts could satisfy the original detection criteria.

Wireshark's Text2pcap utility was used to construct an offline capture containing two synthetic TCP SYN packets.

Neither packet contained application-layer data or botnet-specific communication.

The experiment was conducted entirely offline without initiating live network connections.

### 3.2 Synthetic Dataset Characteristics

| Attribute | Packet 1 | Packet 2 |
|---|---|---|
| Source address | 192.0.2.1 | 192.0.2.1 |
| Destination address | 192.0.2.2 | 192.0.2.2 |
| Source port | 50000 | 50000 |
| Destination port | 5002 | 8080 |
| Transport protocol | TCP | TCP |
| TCP flag | SYN | SYN |
| Frame length | 54 bytes | 54 bytes |
| Application payload | 0 bytes | 0 bytes |
| Ground truth | Benign | Benign |

The first packet intentionally shared a destination port with the previously observed experimental communication.

The second packet served as a negative control using a destination port outside the monitored range.

The remaining packet characteristics were maintained as consistently as possible to isolate the effect of destination port selection.

### 3.3 Synthetic Capture Generation

The synthetic packet descriptions were converted into a PCAP file using the following command.

```cmd
"C:\Program Files\Wireshark\text2pcap.exe" -F pcap C:\Tools\benign-test.txt C:\Tools\08-benign-test.pcap
```

The conversion successfully generated two packets within a 164-byte PCAP file, including capture file overhead.

The resulting dataset was retained for comparative testing of both detection configurations.

### 3.4 Original Detection Results

The synthetic dataset was processed using the original detection configuration.

```cmd
C:\Snort\bin\snort.exe -c C:\Snort\etc\botnet.conf -r C:\Tools\08-benign-test.pcap -A console -k none -K none -q
```

| Packet | Destination Port | Alerts | Classification |
|---|---:|---:|---|
| 1 | 5002 | 1 | False positive |
| 2 | 8080 | 0 | True negative |

The original connection detection rule generated the following alert.

```text
[1:1000101:1] CSN09112 Potential Botnet Connection Attempt
```

The remaining four application-layer detection rules generated no alerts.

### 3.5 Interpretation

The experiment demonstrated that an isolated benign TCP connection attempt could satisfy the original connection detection criteria.

The observed false positive identified a limitation within the initial port-based detection strategy.

Although the original baseline investigation produced zero alerts, the controlled experiment demonstrated that the prototype remained susceptible to false positives when legitimate traffic shared characteristics with the experimental botnet traffic.

The false-positive rate within the controlled synthetic dataset was calculated using:

```text
False Positive Rate = FP / (FP + TN) × 100

False Positive Rate = 1 / (1 + 1) × 100

False Positive Rate = 50%
```

This result represents the behaviour of the detection system within the deliberately constructed two-packet dataset.

The result cannot be generalised to normal production network traffic.

## 4. Detection Rule Refinement

### 4.1 Identification of the Original Limitation

The original connection detection rule generated an alert for every matching initial TCP connection attempt within the monitored destination port range.

```text
alert tcp any any -> any 5000:5010 (msg:"CSN09112 Potential Botnet Connection Attempt"; flags:S,CE; sid:1000101; rev:1;)
```

The rule provided visibility into individual connection attempts but contained no frequency-based criteria to distinguish isolated connections from repeated connection behaviour.

The controlled false-positive experiment demonstrated the need for additional behavioural context.

### 4.2 Introduction of Frequency-Based Detection

The connection detection rule was refined through the introduction of a source-based detection threshold.

```text
alert tcp any any -> any 5000:5010 (msg:"CSN09112 Repeated Potential Botnet Connection Attempts"; flags:S,CE; detection_filter:track by_src, count 3, seconds 5; sid:1000101; rev:2;)
```

The following detection filter was incorporated.

```text
detection_filter:track by_src, count 3, seconds 5;
```

### 4.3 Refinement Parameters

| Parameter | Value | Purpose |
|---|---|---|
| `track by_src` | Source IP address | Tracks matching events associated with each source |
| `count` | 3 | Establishes the number of matches that must be exceeded |
| `seconds` | 5 | Defines the observation interval |
| `sid` | 1000101 | Preserves the original signature identifier |
| `rev` | 2 | Identifies the revised detection rule |

The revised signature required more than three matching connection attempts from the same source within five seconds before generating alerts.

The threshold was informed by the repeated connection attempts identified during behavioural verification.

The experimental capture contained 12 initial connection attempts within approximately 4.14 seconds.

A threshold of three matching attempts was selected to investigate whether isolated connection activity could be suppressed while retaining visibility into the observed repeated behaviour.

The threshold represents an experimental design decision and requires further evaluation before wider deployment.

### 4.4 Configuration Management

Separate configuration and detection rule files were maintained for each version of the prototype.

| Configuration | Original | Refined |
|---|---|---|
| Configuration file | botnet.conf | botnet-refined.conf |
| Detection rules | botnet.rules | botnet-refined.rules |
| Total rules | 5 | 5 |
| Connection rule revision | 1 | 2 |
| Frequency threshold | Disabled | Enabled |
| Application-layer rules | 4 | 4 |

The four application-layer signatures remained unchanged throughout the refinement process.

Preserving the original configuration allowed the revised detection system to be evaluated against an established reference.

## 5. Refined Configuration Validation

The modified detection configuration was validated using Snort's configuration testing mode.

```cmd
C:\Snort\bin\snort.exe -T -c C:\Snort\etc\botnet-refined.conf -r C:\Tools\08-benign-test.pcap -k none -l C:\Snort\log\coursework
```

### Validation Results

| Validation Metric | Result |
|---|---:|
| Snort rules loaded | 5 |
| Detection rules | 5 |
| Decoder rules | 0 |
| Preprocessor rules | 0 |
| Configuration validation | Successful |

Snort successfully loaded the revised detection configuration and completed validation without fatal errors.

The refined detection system was subsequently evaluated against all three experimental datasets.

## 6. Refined Controlled False-Positive Evaluation

The refined configuration was evaluated against the original synthetic benign capture.

The same two packets were retained to ensure consistency between the original and refined experiments.

```cmd
C:\Snort\bin\snort.exe -c C:\Snort\etc\botnet-refined.conf -r C:\Tools\08-benign-test.pcap -A console -k none -K none > C:\Snort\log\baseline\refined-benign.txt 2>&1
```

### Results

| Metric | Original | Refined |
|---|---:|---:|
| Packets analysed | 2 | 2 |
| Alerts generated | 1 | 0 |
| False positives | 1 | 0 |
| True negatives | 1 | 2 |
| Observed false-positive rate | 50% | 0% |

The refined connection detection rule eliminated the previously observed false-positive alert within the controlled dataset.

The isolated matching connection attempt did not exceed the configured frequency threshold.

The negative control packet continued to generate no alerts.

The results demonstrated that incorporating connection frequency improved detection specificity within the controlled experimental scenario.

## 7. Refined Experimental Traffic Evaluation

The refined detection configuration was subsequently evaluated against the original experimental capture.

```cmd
C:\Snort\bin\snort.exe -c C:\Snort\etc\botnet-refined.conf -r C:\Users\Administrator\Desktop\07-botnet-analysis.pcapng -A console -k none -K none > C:\Snort\log\coursework\refined-detection.txt 2>&1
```

### 7.1 Detection Rule Results

| SID | Detection | Original | Refined | Difference |
|---|---|---:|---:|---:|
| 1000101 | Connection attempts | 12 | 9 | -3 |
| 1000102 | Initial application request | 1 | 1 | 0 |
| 1000103 | Controller response | 1 | 1 | 0 |
| 1000104 | Secondary application request | 1 | 1 | 0 |
| 1000105 | Hexadecimal response | 1 | 1 | 0 |
| **Total** | | **16** | **13** | **-3** |

### 7.2 Packet Processing Statistics

| Metric | Original | Refined |
|---|---:|---:|
| Packets processed | 39 | 39 |
| Packets analysed | 39 | 39 |
| Packet processing coverage | 100% | 100% |
| Alerts generated | 16 | 13 |
| Alerts relative to processed packets | 41.026% | 33.333% |
| Application messages detected | 4 | 4 |
| Detection rules triggered | 5 | 5 |

The introduction of the frequency threshold reduced connection-related alerts from 12 to nine.

The first three matching connection attempts contributed towards the configured threshold without generating individual alerts.

The remaining nine matching attempts generated alerts after the threshold was exceeded.

All four application-layer messages continued to trigger their corresponding signatures.

### 7.3 Detection Timing

The original and refined connection detection timestamps were compared to establish the effect of introducing the frequency threshold.

| Detection Configuration | First Connection Alert |
|---|---|
| Original | 03:54:20.564682 |
| Refined | 03:54:22.110283 |

The difference between the first recorded connection alerts was calculated as follows.

```text
22.110283 - 20.564682 = 1.545601 seconds
```

The refined configuration introduced an additional delay of approximately 1.55 seconds before the first connection-related alert was generated within the experimental capture.

This delay represents the time required for the observed connection activity to exceed the configured threshold.

The result demonstrates a measurable trade-off between immediate detection and improved alert specificity.

## 8. Refined Background Traffic Evaluation

The refined detection configuration was tested against the converted Windows Server baseline capture.

```cmd
C:\Snort\bin\snort.exe -c C:\Snort\etc\botnet-refined.conf -r C:\Users\Administrator\Desktop\05-windows-server-baseline.pcap -A console -k none -K none > C:\Snort\log\baseline\refined-baseline.txt 2>&1
```

### Results

| Metric | Original | Refined |
|---|---:|---:|
| Packets received | 27 | 27 |
| Packets analysed | 27 | 27 |
| Packets dropped | 0 | 0 |
| Packets filtered | 0 | 0 |
| Alerts generated | 0 | 0 |
| Observed false positives | 0 | 0 |

The refined configuration maintained the original baseline result of zero observed false positives.

The introduction of the frequency threshold did not introduce additional alerts within the recorded background traffic.

## 9. Comparative Performance Evaluation

The following table summarises the experimental results across all three datasets.

| Evaluation Metric | Original | Refined |
|---|---:|---:|
| Experimental packets analysed | 39 | 39 |
| Connection alerts | 12 | 9 |
| Application-layer alerts | 4 | 4 |
| Total experimental alerts | 16 | 13 |
| Background packets analysed | 27 | 27 |
| Background false positives | 0 | 0 |
| Synthetic benign packets analysed | 2 | 2 |
| Synthetic false positives | 1 | 0 |
| Total packets evaluated | 68 | 68 |
| Total alerts across all datasets | 17 | 13 |

### 9.1 Experimental Alert Reduction

The percentage reduction in alerts generated against the experimental capture was calculated using the following formula.

```text
Alert Reduction = ((Original Alerts - Refined Alerts) / Original Alerts) × 100

Alert Reduction = ((16 - 13) / 16) × 100

Alert Reduction = 18.75%
```

### 9.2 Connection Alert Reduction

```text
Connection Alert Reduction = ((12 - 9) / 12) × 100

Connection Alert Reduction = 25%
```

### 9.3 Controlled False-Positive Reduction

```text
False-Positive Reduction = ((1 - 0) / 1) × 100

False-Positive Reduction = 100%
```

The single observed false positive was eliminated following refinement.

### 9.4 Application-Layer Detection Retention

```text
Detection Retention = (Refined Application Alerts / Original Application Alerts) × 100

Detection Retention = (4 / 4) × 100

Detection Retention = 100%
```

### 9.5 Overall Alert Reduction

Across all three experimental datasets, the original configuration generated 17 alerts while the refined configuration generated 13 alerts.

```text
Overall Alert Reduction = ((17 - 13) / 17) × 100

Overall Alert Reduction = 23.53%
```

### 9.6 Summary of Measured Outcomes

| Performance Indicator | Observed Result |
|---|---:|
| Experimental alert reduction | 18.75% |
| Connection alert reduction | 25% |
| Controlled false-positive reduction | 100% |
| Application-layer detection retention | 100% |
| Overall alert reduction | 23.53% |
| Additional initial detection delay | 1.55 seconds |

The refined configuration reduced overall alert volume while retaining all previously observed application-layer detections.

The reduction in alert volume included three intentionally suppressed connection alerts and one eliminated false positive.

These measurements describe the evaluated datasets and do not establish general detection accuracy.

## 10. Critical Evaluation

### 10.1 Detection Specificity

The original detection configuration provided immediate visibility into individual connection attempts.

However, the controlled benign experiment demonstrated that destination port and TCP flag characteristics were insufficient to distinguish every legitimate connection from the observed experimental activity.

Introducing frequency-based detection improved specificity within the controlled dataset.

The revised configuration successfully distinguished the isolated synthetic connection attempt from the repeated connection behaviour recorded during dynamic analysis.

### 10.2 Alert Fatigue

The original connection detection rule generated 12 individual alerts during a relatively short period.

In an operational security environment, excessive alert generation may increase analyst workload and contribute towards alert fatigue.

The refined configuration reduced the number of connection-related alerts by 25% while retaining visibility into repeated activity.

This reduction may improve the operational usefulness of the generated alerts, although analyst workload was not directly measured during the investigation.

### 10.3 Detection Sensitivity

The introduction of a frequency threshold created a measurable sensitivity trade-off.

The initial three matching connection attempts no longer generated individual alerts.

Consequently, lower-frequency activity may remain unreported by the refined connection detection rule.

The experiment also identified an additional initial detection delay of approximately 1.55 seconds.

The suitability of this trade-off would depend on the monitoring requirements and risk tolerance of the intended deployment environment.

### 10.4 Complementary Detection Techniques

The four application-layer signatures remained unchanged throughout the investigation.

All four recorded application-layer messages continued to generate alerts following connection rule refinement.

This demonstrated the benefit of combining transport-layer behavioural detection with more specific application-layer signatures within the experimental dataset.

### 10.5 Remaining False-Positive Potential

Although the revised configuration eliminated the observed synthetic false positive, legitimate applications may also generate repeated connection attempts within a short observation period.

For example, service availability checks, automated connection retries and application recovery mechanisms may exhibit similar behavioural characteristics.

Further testing against representative legitimate workloads would be required to determine an appropriate operational threshold.

## 11. Experimental Limitations

### 11.1 Dataset Size

The combined evaluation dataset contained 68 packets, including only two deliberately constructed synthetic benign packets.

The absence of false positives following refinement cannot establish a universal zero false-positive rate.

A larger and more diverse dataset would be required to estimate operational detection performance reliably.

### 11.2 Dataset Independence

The original experimental capture informed the development of the detection signatures and subsequent threshold selection.

This introduces a risk of overfitting the detection system to previously observed characteristics.

Independent experimental captures would be required to establish whether the detection rules generalise to previously unseen traffic.

### 11.3 Threshold Selection

The selected threshold was informed by a single recorded communication sequence.

Alternative thresholds and observation intervals were not extensively evaluated.

Further investigation would be required to establish the most appropriate balance between alert volume, detection sensitivity and detection delay.

### 11.4 Application-Layer Detection

Exact content matching and payload-length restrictions may limit detection coverage where message structures differ from the observed experimental traffic.

The prototype has demonstrated successful identification of the recorded application-layer representations.

Its effectiveness against alternative message formats remains unverified.

### 11.5 Network Architecture

The experimental botnet traffic was recorded through the standalone loopback interface, while the background traffic originated from an Ethernet interface.

The differences between these capture environments limit direct comparison of their underlying network characteristics.

The behaviour of the prototype across routed networks, multiple communicating hosts and production firewall infrastructure remains unverified.

### 11.6 Offline Inspection

Offline packet inspection enabled repeatable testing against identical datasets.

However, live processing performance, resource utilisation under sustained network load and operational scalability were outside the scope of the completed evaluation.

## 12. Recommendations for Further Evaluation

Future investigation could improve the reliability of the evaluation through:

- Collection of additional independent experimental captures.
- Evaluation against larger legitimate traffic datasets.
- Testing of legitimate applications operating within overlapping port ranges.
- Comparative evaluation of alternative detection thresholds.
- Measurement of live detection performance and resource utilisation.
- Evaluation across multiple network segments.
- Assessment of detection effectiveness following application message variation.

These additional experiments would support a more comprehensive assessment of detection reliability and operational suitability.

## 13. Conclusion

The original detection prototype successfully identified all 16 anticipated experimental events but generated a false-positive alert during controlled benign testing.

Refinement of the connection detection rule introduced a source-based frequency threshold.

The revised configuration eliminated the single observed controlled false positive, reduced experimental alert volume by 18.75% and retained detection of all four recorded application-layer messages.

The refinement also introduced an additional initial detection delay of approximately 1.55 seconds, demonstrating the trade-off between immediate detection and improved specificity.

The investigation established the importance of evaluating detection signatures against both experimental and legitimate traffic.

The refined prototype demonstrated improved specificity within the evaluated datasets, although broader independent testing would be required before production deployment.

## Supporting Evidence

### Configuration and Test Files

- [Refined Snort Configuration](botnet-refined.conf)
- [Refined Detection Rules](botnet-refined.rules)
- [Synthetic Benign Test Capture](08-benign-test.pcap)

### Original Detection Evaluation

- [85 - Snort Baseline Evaluation](85-snort-baseline-evaluation.png)
- [86 - Controlled False-Positive Test](86-controlled-false-positive-test.png)

### Rule Refinement and Validation

- [87 - Refined Snort Detection Rules](87-refined-snort-detection-rules.png)
- [88a - Refined Rules Loaded](88a-refined-rules-loaded.png)
- [88b - Refined Configuration Validation](88b-refined-configuration-validated.png)

### Comparative Detection Testing

- [89 - Refined False-Positive Test](89-refined-false-positive-test.png)
- [90 - Refined Botnet Detection](90-refined-botnet-detection.png)
- [91 - Refined Baseline Evaluation](91-refined-baseline-evaluation.png)

### Related Investigations

- [10 - Replacement Baseline](../10-Replacement-Baseline/)
- [12 - Dynamic Analysis](../12-Dynamic-Analysis/)
- [14 - Behavioural Verification](../14-Behavioural-Verification/)
- [15 - Snort Detection Rules](../15-Snort-Detection-Rules/)
- [Original Snort Configuration](../15-Snort-Detection-Rules/botnet.conf)
- [Original Detection Rules](../15-Snort-Detection-Rules/botnet.rules)
- [Original Experimental Capture](../12-Dynamic-Analysis/07-botnet-analysis.pcapng)
