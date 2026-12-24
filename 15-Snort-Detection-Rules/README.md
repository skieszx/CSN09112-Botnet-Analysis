# 15 - Snort Detection Rules

## Objective

The objective of this investigation was to develop, implement and validate a prototype Intrusion Detection System (IDS) capable of identifying network activity associated with the supplied bot agent and controller.

Custom Snort detection rules were developed using the behavioural characteristics identified during the preceding dynamic analysis and behavioural verification investigations.

The prototype incorporated transport-layer inspection, application-layer signatures, payload-length restrictions and regular expression matching.

## 1. Detection Environment

| Component | Configuration |
|---|---|
| Operating system | Windows Server 2022 Standard Evaluation |
| IDS software | Snort 2.9.20 WIN64 (Build 82) |
| Inspection method | Offline packet capture analysis |
| Configuration file | botnet.conf |
| Detection rules file | botnet.rules |
| Experimental capture | 07-botnet-analysis.pcapng |
| Custom detection rules | 5 |

Offline packet inspection was selected to provide a consistent and repeatable testing environment.

The independently acquired experimental capture was retained throughout the investigation, allowing subsequent rule modifications to be evaluated against identical network traffic.

## 2. Detection Strategy

The dynamic analysis conducted during Section 12 identified several network characteristics suitable for intrusion detection.

| Observed Characteristic | Detection Method |
|---|---|
| Sequential TCP connection attempts | TCP flag and destination port inspection |
| Initial application request | Content-based signature |
| Initial controller response | Content-based signature |
| Secondary application request | Content and payload-length inspection |
| Hexadecimal response | Regular expression and payload-length matching |
| Consistent CRLF termination | Application message structure verification |

Multiple detection techniques were incorporated to reduce reliance on individual network characteristics and provide visibility into different stages of the observed communication.

## 3. Snort Configuration

A dedicated Snort configuration file was created to separate the botnet detection prototype from the previously established ICMP validation environment.

The following configuration was implemented within `botnet.conf`.

```text
var RULE_PATH C:\Snort\rules
dynamicpreprocessor directory C:\Snort\lib\snort_dynamicpreprocessor
dynamicengine C:\Snort\lib\snort_dynamicengine\sf_engine.dll
include $RULE_PATH/botnet.rules
```

The configuration established the custom rules directory, loaded the dynamic detection engine and referenced the newly developed detection rules.

The original configuration was preserved to maintain the integrity of the earlier validation experiments.

## 4. Custom Detection Rule Development

Five custom detection rules were developed using unique Snort Signature Identifiers (SIDs).

| SID | Detection Purpose | Detection Technique |
|---|---|---|
| 1000101 | Connection attempts | TCP flags and destination ports |
| 1000102 | Initial application request | Content and depth |
| 1000103 | Controller response | Content matching |
| 1000104 | Secondary application request | Content and payload size |
| 1000105 | Hexadecimal response | PCRE and payload size |

### 4.1 Rule 1 – Connection Attempt Detection

```text
alert tcp any any -> any 5000:5010 (msg:"CSN09112 Potential Botnet Connection Attempt"; flags:S,CE; sid:1000101; rev:1;)
```

The first detection rule was designed to identify initial TCP connection attempts within the destination port range associated with the coursework applications.

The `flags:S,CE` option identifies SYN packets while accommodating the additional CWR and ECE flags observed during dynamic analysis.

The destination port range was selected using the coursework specification and the connection behaviour identified within the experimental capture.

#### Justification

Dynamic analysis identified 12 initial TCP connection attempts across three destination ports before application-layer communication occurred.

Detecting these attempts provided visibility into the preliminary connection behaviour.

#### Limitation

Legitimate applications may communicate through the same destination port range. Consequently, this rule has the potential to generate false-positive alerts.

This limitation was investigated during the subsequent detection evaluation.

### 4.2 Rule 2 – Initial Application Request

```text
alert tcp any any -> any 5000:5010 (msg:"CSN09112 Bot Initial Request Detected"; content:"isthisit "; depth:9; sid:1000102; rev:1;)
```

The second detection rule was developed using the initial application request identified within packet 27 of the experimental capture.

The `content` option identifies the observed textual prefix, while `depth:9` restricts inspection to the first nine bytes of the TCP payload.

#### Justification

The original request contained the following application data.

```text
isthisit 212503
```

The numerical component was excluded from the signature to avoid restricting detection to the specific numerical value observed during the experiment.

The detection rule therefore focuses on the textual prefix identified during application-layer analysis.

#### Limitation

The signature depends on the presence and position of the selected plaintext content. Variations in the message format may affect detection effectiveness.

### 4.3 Rule 3 – Controller Response Detection

```text
alert tcp any 5000:5010 -> any any (msg:"CSN09112 Controller Response Detected"; content:"Thanks. Here it is"; sid:1000103; rev:1;)
```

The third detection rule was developed using the initial controller response identified within packet 29.

The original response contained the following application data.

```text
Thanks. Here it is ... FOX
```

The source port restriction reflects the observed direction of communication between the controller and bot agent.

#### Justification

The signature identifies the textual portion of the recorded response while excluding the final response value.

Monitoring both communication directions provides additional visibility into the observed request-response relationship.

#### Limitation

The consistency of the selected textual content across independent application executions has not been established.

### 4.4 Rule 4 – Secondary Application Request

```text
alert tcp any any -> any 5000:5010 (msg:"CSN09112 Bot Secondary Request Detected"; content:"showit|0D 0A|"; dsize:8; sid:1000104; rev:1;)
```

The fourth detection rule combined application content inspection, hexadecimal message termination and an exact payload-length restriction.

The original application request was identified within packet 31.

```text
showit
```

The recorded payload consisted of six readable characters followed by a two-byte carriage return and line feed sequence.

| Characteristic | Value |
|---|---|
| Application content | showit |
| Content length | 6 bytes |
| Message terminator | 0D 0A |
| Total payload length | 8 bytes |

#### Justification

Combining the message content, termination sequence and expected payload length increased signature specificity compared with unrestricted content matching.

#### Limitation

Exact payload-length restrictions may affect detection where application messages vary in length or are distributed across multiple TCP segments.

### 4.5 Rule 5 – Hexadecimal Response Detection

```text
alert tcp any 5000:5010 -> any any (msg:"CSN09112 Potential Hexadecimal Controller Response"; dsize:42; pcre:"/^[a-fA-F0-9]{40}\x0D\x0A$/"; sid:1000105; rev:1;)
```

The fifth detection rule incorporated a Perl Compatible Regular Expression (PCRE) to identify the structure of the final application response recorded within packet 33.

The following response was observed during dynamic analysis.

```text
6f63ef37e30948de2a04608595d65fa8a16df979
```

The detection criteria incorporated the following characteristics.

| Rule Component | Purpose |
|---|---|
| `dsize:42` | Restricts inspection to a 42-byte payload |
| `^` | Identifies the beginning of the inspected data |
| `[a-fA-F0-9]` | Matches hexadecimal characters |
| `{40}` | Requires exactly 40 matching characters |
| `\x0D\x0A` | Identifies CRLF message termination |
| `$` | Identifies the end of the inspected data |

#### Justification

The final response contained a sequence of hexadecimal characters whose underlying meaning remained unverified.

Structural detection was selected to identify the observed response format without depending on the exact hexadecimal value recorded during the experiment.

#### Limitation

Hexadecimal character sequences may also occur within legitimate application traffic.

Additional packet characteristics were therefore incorporated to improve detection specificity.

The effectiveness of this rule against alternative response formats requires further evaluation.

## 5. Configuration Validation

The completed detection configuration was validated using Snort's configuration testing mode.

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
| Option chains | 5 |
| Rule chain headers | 2 |
| Configuration validation | Successful |

Snort successfully loaded all five custom detection rules and completed configuration validation without fatal errors.

Configuration validation established that the developed signatures were syntactically accepted by the installed Snort version.

Further experimental testing was required to establish whether the signatures generated the intended alerts.

## 6. Experimental Detection Testing

The independently acquired experimental capture was processed using the custom detection configuration.

```cmd
C:\Snort\bin\snort.exe -c C:\Snort\etc\botnet.conf -r C:\Users\Administrator\Desktop\07-botnet-analysis.pcapng -A console -k none -K none -q
```

### Execution Parameters

| Parameter | Purpose |
|---|---|
| `-c` | Specifies the Snort configuration file |
| `-r` | Reads packets from the recorded capture |
| `-A console` | Displays generated alerts within the console |
| `-k none` | Disables checksum validation |
| `-K none` | Disables packet logging |
| `-q` | Suppresses non-essential console output |

Checksum validation was disabled during offline inspection following the checksum-related compatibility issues encountered during earlier validation testing.

This setting was maintained consistently throughout subsequent comparative experiments.

## 7. Detection Results

The anticipated detection events were established using the packet-level observations documented during dynamic analysis.

### Expected and Observed Alerts

| SID | Detection | Expected | Observed |
|---|---|---:|---:|
| 1000101 | Connection attempts | 12 | 12 |
| 1000102 | Initial application request | 1 | 1 |
| 1000103 | Controller response | 1 | 1 |
| 1000104 | Secondary application request | 1 | 1 |
| 1000105 | Hexadecimal response | 1 | 1 |
| **Total** | | **16** | **16** |

All five detection rules successfully generated their anticipated alerts within the experimental dataset.

### Application-Layer Detection Correlation

The generated application-layer alerts were compared against the corresponding Wireshark packet observations.

| Packet | Payload Length | Associated SID | Detection Result |
|---|---:|---|---|
| 27 | 17 bytes | 1000102 | Detected |
| 29 | 28 bytes | 1000103 | Detected |
| 31 | 8 bytes | 1000104 | Detected |
| 33 | 42 bytes | 1000105 | Detected |

All four independently identified application-layer messages generated corresponding Snort alerts.

This correlation demonstrated that the developed signatures successfully identified the observed application communication within the recorded dataset.

## 8. Packet Processing Statistics

A separate execution was conducted to obtain the complete packet processing statistics.

The resulting console output was redirected to a text file to preserve the experimental results.

```cmd
C:\Snort\bin\snort.exe -c C:\Snort\etc\botnet.conf -r C:\Users\Administrator\Desktop\07-botnet-analysis.pcapng -A console -k none -K none > C:\Snort\log\coursework\detection-results.txt 2>&1
```

### Processing Results

| Metric | Result |
|---|---:|
| Packets received | 39 |
| Packets analysed | 39 |
| Packets dropped | 0 |
| Packets filtered | 0 |
| Alerts generated | 16 |
| Packet processing coverage | 100% |
| Alerts relative to processed packets | 41.026% |
| Detection rules successfully triggered | 5/5 |

All 39 packets were successfully processed without recorded packet loss.

The reported alert proportion of 41.026% represents the number of generated alerts relative to the total number of packets processed.

This percentage does not represent classification accuracy.

### Expected Event Coverage

The proportion of anticipated detection events successfully identified was calculated as follows.

```text
Expected Event Coverage = (Observed Expected Events / Total Expected Events) × 100

Expected Event Coverage = (16 / 16) × 100

Expected Event Coverage = 100%
```

The prototype identified all anticipated events within the experimental dataset.

## 9. Critical Evaluation

The initial detection results demonstrated successful identification of the recorded connection behaviour and application-layer communications.

Combining multiple detection techniques provided visibility into different stages of the observed activity.

The port-based detection rule identified preliminary connection attempts, while the application-layer signatures provided more specific evidence of the recorded communication behaviour.

The regular expression signature additionally demonstrated the ability to identify a message through its structure without relying on an exact recorded response value.

However, several limitations were identified.

### 9.1 False-Positive Potential

The initial connection detection rule was comparatively broad because it generated alerts for individual connection attempts within the selected destination port range.

Legitimate applications operating within the same range could satisfy these detection criteria.

### 9.2 Dataset Dependency

The experimental capture informed both signature development and initial detection testing.

This introduces a risk of overfitting the detection rules to the observed dataset.

Although all anticipated events were successfully identified, additional independent datasets would be required to establish generalisation to previously unseen traffic.

### 9.3 Application Message Variation

Several detection rules depend on specific plaintext characteristics, message lengths and termination sequences.

Changes in application behaviour or TCP segmentation may affect detection coverage.

### 9.4 Offline Inspection Limitations

Offline inspection provided a repeatable experimental environment.

However, the investigation did not establish real-time detection performance, processing latency or scalability under sustained network traffic.

## 10. Conclusion

Five custom Snort detection rules were successfully developed, implemented and validated using independently acquired experimental network traffic.

The prototype incorporated destination port inspection, TCP flag analysis, application content matching, payload-length restrictions and regular expression matching.

All five detection rules generated their anticipated alerts, identifying 16 expected events across 39 recorded packets.

The four application-layer messages identified during dynamic analysis were successfully detected.

The initial results established the functionality of the prototype while identifying opportunities for further investigation into false-positive behaviour and detection rule refinement.

The subsequent evaluation examines these limitations through background traffic analysis, controlled benign testing and comparative rule refinement.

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
- [13 - Static Analysis](../13-Static-Analysis/)
- [14 - Behavioural Verification](../14-Behavioural-Verification/)
- [Experimental Packet Capture](../12-Dynamic-Analysis/07-botnet-analysis.pcapng)
