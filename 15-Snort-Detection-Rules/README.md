# 15 - Snort Detection Rules

## Objective

The objective of this investigation was to develop and implement a prototype intrusion detection system capable of identifying network activity associated with the supplied bot agent and controller.

Detection signatures were developed using the independently acquired packet capture and behavioural characteristics established during the preceding investigations.

The prototype incorporated port-based, content-based and structural detection techniques.

## 1. Detection Environment

| Component | Configuration |
|---|---|
| Operating system | Windows Server 2022 |
| IDS software | Snort 2.9.20 WIN64 |
| Build | 82 |
| Detection mode | Offline packet analysis |
| Configuration file | botnet.conf |
| Rules file | botnet.rules |
| Experimental capture | 07-botnet-analysis.pcapng |
| Custom detection rules | 5 |

A separate Snort configuration was created to preserve the original configuration used during initial ICMP detection validation.

This allowed the botnet-specific detection rules to be developed and evaluated independently.

## 2. Detection Methodology

The detection system was developed using characteristics identified during dynamic analysis and behavioural verification.

| Observed Characteristic | Detection Approach |
|---|---|
| Sequential TCP connection attempts | Port and TCP flag inspection |
| Initial application request | Content matching |
| Initial controller response | Content matching |
| Secondary application request | Content and payload length matching |
| Hexadecimal-looking response | Regular expression and payload length matching |
| Consistent CRLF termination | Binary content matching |

The detection rules were designed to examine multiple characteristics of the recorded communications.

This approach allowed the effectiveness and limitations of different detection techniques to be evaluated separately.

## 3. Snort Configuration

The following configuration was implemented within botnet.conf.

```text
var RULE_PATH C:\Snort\rules
dynamicpreprocessor directory C:\Snort\lib\snort_dynamicpreprocessor
dynamicengine C:\Snort\lib\snort_dynamicengine\sf_engine.dll
include $RULE_PATH/botnet.rules
```

The configuration references the Windows installation directories and loads the independently developed detection rules.

The original ICMP validation rule was excluded from the experimental configuration to prevent unrelated alerts from affecting the results.

## 4. Custom Detection Rules

Five custom signatures were developed.

Each signature was assigned a unique local Snort identifier and an initial revision number of one.

| Rule | SID | Detection Method |
|---|---|---|
| 1 | 1000101 | TCP connection attempts |
| 2 | 1000102 | Initial application request |
| 3 | 1000103 | Initial controller response |
| 4 | 1000104 | Secondary application request |
| 5 | 1000105 | Hexadecimal response structure |

### Rule 1 - Connection Attempt Detection

```text
alert tcp any any -> any 5000:5010 (msg:"CSN09112 Potential Botnet

**All five files received and checked.** ✅

I've inspected the actual configuration files, compared both rule sets and examined the synthetic PCAP.

| File | Verification |
|---|---|
| `botnet.conf` | ✅ References original rules |
| `botnet.rules` | ✅ Contains all five original rules |
| `botnet-refined.conf` | ✅ References refined rules |
| `botnet-refined.rules` | ✅ Threshold implemented and revision updated |
| `08-benign-test.pcap` | ✅ Contains two synthetic TCP SYN packets |

Only Rule 1 was modified during refinement. Rules 2–5 remain identical, which makes your comparative evaluation stronger because you've controlled the other variables.

Let's get both GitHub sections completed.

# Section 15 — Snort Detection Rules

## Folder name

```text
15-Snort-Detection-Rules
```

## Files to upload

```text
15-Snort-Detection-Rules/
├── README.md
├── botnet.rules
├── botnet.conf
├── 81-custom-snort-detection-rules.png
├── 82a-snort-rules-loaded.png
├── 82b-snort-configuration-validated.png
├── 83-snort-botnet-detection.png
└── 84-snort-detection-statistics.png
```

## README.md — Copy and paste

````markdown
# 15 - Snort Detection Rules

## Objective

The objective of this investigation was to develop and implement a prototype intrusion detection system capable of identifying network activity associated with the supplied bot agent and controller.

The detection rules were developed using behavioural characteristics independently identified during the preceding dynamic analysis and behavioural verification investigations.

The prototype combined transport-layer indicators, application-layer signatures, payload length restrictions and regular expression matching.

## 1. Detection Environment

| Component | Configuration |
|---|---|
| Operating system | Windows Server 2022 Standard Evaluation |
| IDS software | Snort 2.9.20 WIN64 |
| Inspection method | Offline packet capture analysis |
| Configuration file | botnet.conf |
| Detection rules | botnet.rules |
| Experimental dataset | 07-botnet-analysis.pcapng |
| Custom detection rules | 5 |

Offline analysis was selected to provide a consistent and repeatable testing environment.

Using the same recorded dataset allowed detection rules to be evaluated without introducing additional network traffic or requiring repeated application execution.

## 2. Detection Strategy

The preceding investigation identified several characteristics suitable for network-based intrusion detection.

| Observed Characteristic | Proposed Detection Method |
|---|---|
| Sequential TCP connection attempts | TCP flag and destination port analysis |
| Initial application request | Content-based signature |
| Initial controller response | Content-based signature |
| Secondary application request | Content and payload-length matching |
| Hexadecimal response | Regular expression and payload-length matching |
| Consistent CRLF termination | Application message structure verification |

Multiple detection techniques were incorporated to reduce reliance on a single behavioural characteristic.

## 3. Snort Configuration

A dedicated configuration file was created to separate the botnet detection prototype from the previously established ICMP validation environment.

The following configuration was implemented.

```text
var RULE_PATH C:\Snort\rules
dynamicpreprocessor directory C:\Snort\lib\snort_dynamicpreprocessor
dynamicengine C:\Snort\lib\snort_dynamicengine\sf_engine.dll
include $RULE_PATH/botnet.rules
```

The configuration established the custom rules directory, loaded the dynamic detection engine and referenced the newly developed detection rules.

The original configuration was retained to preserve the earlier experimental environment.

## 4. Custom Detection Rule Development

Five custom detection rules were developed using unique Snort signature identifiers.

| SID | Detection Purpose | Detection Technique |
|---|---|---|
| 1000101 | Connection attempts | TCP flags and destination ports |
| 1000102 | Initial application request | Content and depth |
| 1000103 | Controller response | Content matching |
| 1000104 | Secondary application request | Content and payload size |
| 1000105 | Hexadecimal response | PCRE and payload size |

### Rule 1 - Connection Attempt Detection

**SID 1000101**

The first rule was designed to identify initial TCP connection attempts within the coursework-associated destination port range.

TCP flag inspection was incorporated to distinguish initial connection attempts from established communication.

The rule also accommodated Explicit Congestion Notification flags observed within the experimental capture.

#### Justification

Dynamic analysis established that repeated connection attempts occurred before successful application communication.

Detecting these attempts provided visibility into the preliminary connection behaviour.

#### Limitation

Destination ports are not exclusive to botnet communications.

Legitimate applications communicating through the same port range could generate false-positive alerts.

This limitation was subsequently investigated through controlled testing.

### Rule 2 - Initial Application Request

**SID 1000102**

The second rule was developed using the initial application request identified within TCP Stream 11.

The signature examined the beginning of the TCP payload for the previously observed readable request prefix.

A depth restriction was incorporated to constrain the content search to the expected payload position.

#### Justification

The numerical component of the observed request was excluded from the signature to avoid unnecessarily restricting detection to one recorded value.

The rule therefore focused on the observed textual structure.

#### Limitation

The rule remains dependent on the presence and position of the selected plaintext content.

### Rule 3 - Controller Response Detection

**SID 1000103**

The third rule was designed to identify the readable controller response observed during application-layer analysis.

Source port restrictions were incorporated to reflect the observed direction of communication.

#### Justification

Detection of controller responses provides additional evidence of bidirectional application communication.

The signature examined the recurring textual structure while excluding the final response value.

#### Limitation

The consistency of this response across independent experimental executions has not been established.

### Rule 4 - Secondary Application Request

**SID 1000104**

The fourth rule combined application content inspection with an exact payload-length restriction.

The observed message termination sequence was incorporated into the signature.

#### Justification

Packet 31 contained an eight-byte application payload, including the two-byte CRLF terminator.

Combining these characteristics increased the specificity of the detection rule compared with unrestricted content matching.

#### Limitation

Exact payload-length matching may reduce detection coverage where application messages are segmented differently or vary in length.

### Rule 5 - Hexadecimal Response Detection

**SID 1000105**

The fifth rule used a Perl Compatible Regular Expression (PCRE) to identify the structure of the final application response.

The detection criteria incorporated:

- A 42-byte TCP payload.
- A sequence of 40 hexadecimal characters.
- A terminating CRLF sequence.
- The observed communication direction.

#### Justification

The final recorded response contained a hexadecimal character sequence whose underlying meaning remained unverified.

Structural detection was selected to identify the observed message format without depending on the exact recorded value.

#### Limitation

Hexadecimal strings may also occur within legitimate applications.

The rule therefore incorporated additional packet characteristics to improve specificity.

## 5. Configuration Validation

The prototype configuration was validated using Snort's configuration testing mode.

```cmd
C:\Snort\bin\snort.exe -T -c C:\Snort\etc\botnet.conf -r C:\Users\Administrator\Desktop\07-botnet-analysis.pcapng -k none -l C:\Snort\log\coursework
```

### Validation Results

| Validation Metric | Result |
|---|---:|
| Snort rules loaded | 5 |
| Detection rules | 5 |
| Decoder rules | 0 |
| Preprocessor rules | 0 |
| Rule chain headers | 2 |
| Configuration validation | Successful |

Snort successfully loaded all five custom detection rules and completed configuration validation without fatal errors.

## 6. Experimental Detection Testing

The independently acquired experimental capture was processed using the custom detection configuration.

```cmd
C:\Snort\bin\snort.exe -c C:\Snort\etc\botnet.conf -r C:\Users\Administrator\Desktop\07-botnet-analysis.pcapng -A console -k none -K none -q
```

Checksum validation was disabled during offline inspection following the checksum-related compatibility issues encountered during earlier validation testing.

This configuration was applied consistently across the comparative experiments.

### Expected and Observed Alerts

| SID | Detection | Expected | Observed |
|---|---|---:|---:|
| 1000101 | Connection attempts | 12 | 12 |
| 1000102 | Initial application request | 1 | 1 |
| 1000103 | Controller response | 1 | 1 |
| 1000104 | Secondary request | 1 | 1 |
| 1000105 | Hexadecimal response | 1 | 1 |
| Total | | 16 | 16 |

All five detection rules generated their anticipated alerts within the experimental dataset.

## 7. Packet Processing Statistics

| Metric | Result |
|---|---:|
| Packets received | 39 |
| Packets analysed | 39 |
| Packets dropped | 0 |
| Packets filtered | 0 |
| Alerts generated | 16 |
| Packet processing coverage | 100% |
| Alerts relative to processed packets | 41.026% |

Snort successfully processed all 39 recorded packets.

The reported alert proportion of 41.026% represents the number of generated alerts relative to the number of packets processed.

Detection effectiveness was evaluated separately by comparing anticipated events against observed alerts.

## 8. Initial Evaluation

The prototype successfully identified all 16 anticipated events within the experimental capture.

All four application-layer messages generated corresponding alerts, demonstrating that the recorded request and response characteristics could be identified through custom Snort signatures.

However, the same capture was used during both signature development and initial testing.

Consequently, the observed results demonstrate successful detection of known experimental traffic but cannot independently establish effectiveness against previously unseen traffic.

Further evaluation was required to investigate false-positive behaviour and the potential benefits of detection rule refinement.

## 9. Conclusion

Five custom Snort detection rules were successfully developed, validated and tested against independently acquired experimental traffic.

The prototype combined transport-layer detection, plaintext signatures, payload-length restrictions and regular expression matching.

All five detection rules generated their anticipated alerts.

The subsequent investigation evaluates the prototype against background traffic and controlled benign communication to identify opportunities for refinement.

## Supporting Evidence

### Configuration Files

- [Original Snort Configuration](botnet.conf)
- [Original Detection Rules](botnet.rules)

### Experimental Screenshots

- [81 - Custom Snort Detection Rules](81-custom-snort-detection-rules.png)
- [82a - Detection Rules Loaded](82a-snort-rules-loaded.png)
- [82b - Configuration Validation](82b-snort-configuration-validated.png)
- [83 - Botnet Detection Results](83-snort-botnet-detection.png)
- [84 - Packet Processing Statistics](84-snort-detection-statistics.png)

### Related Investigations

- [12 - Dynamic Analysis](../12-Dynamic-Analysis/)
- [14 - Behavioural Verification](../14-Behavioural-Verification/)
- [Experimental Packet Capture](../12-Dynamic-Analysis/07-botnet-analysis.pcapng)
