# 06 – Experimental Methodology

## 1. Objective

The objective of this investigation is to identify botnet
behaviour, analyse network communications and evaluate
the effectiveness of Snort detection rules and firewall
restrictions within a controlled virtual environment.

## 2. Experimental Design

The investigation will be conducted in several stages
to allow comparisons between normal network activity
and botnet-related behaviour.

| Stage | Description |
|-------|-------------|
| 1 | Establish baseline network activity |
| 2 | Verify external network isolation |
| 3 | Investigate host and network behaviour |
| 4 | Analyse captured network communications |
| 5 | Conduct supporting static analysis |
| 6 | Develop Snort detection rules |
| 7 | Test detection accuracy and false positives |
| 8 | Implement and evaluate firewall restrictions |

## 3. Repeatability

The connected and isolated baseline captures serve as
preliminary reference observations for identifying
existing background network activity.

Three observations are planned for each principal
dynamic analysis and IDS evaluation condition to
assess the consistency of findings and reduce the
influence of anomalous results.

Network addressing, monitoring interfaces and
observation periods will remain consistent wherever
possible.

Any variations between experimental conditions will
be documented and considered during evaluation.

An additional baseline was collected under isolated
network conditions, as documented in Section 07,
to support subsequent experimental comparisons.

## 4. Evidence Collection

The following evidence will be retained throughout
the investigation:

- Wireshark packet captures (PCAPNG)
- Network protocol statistics
- TCP stream analysis
- Host activity observations
- Snort alerts
- Firewall logs
- Screenshots of experimental findings

## 5. Evaluation Criteria

Snort detection rules will be evaluated against
identified botnet activity and benign baseline traffic
to assess detection accuracy, false positives and
false negatives.

Firewall effectiveness will be evaluated by comparing
network communications before and after defensive
restrictions are implemented.

## 6. Deviations from the Original Methodology

The original experimental methodology was established before the loss of access to the university-provided Apporto infrastructure.

Following the removal of the original virtual machines, a replacement standalone Windows Server environment was established. This required changes to the planned experimental architecture and evaluation procedures.

The following deviations were recorded.

| Original Plan | Implemented Approach |
|---------------|----------------------|
| Distributed virtualised environment | Standalone Windows Server virtual machine |
| Three independent observations per principal condition | One documented principal dynamic capture with subsequent offline analysis |
| Network-based firewall evaluation | Host-based Windows Defender Firewall evaluation |
| Firewall log analysis | Effective policy verification and controlled connectivity testing |
| Independent repetition of detection experiments | Comparative offline testing using identical retained packet captures |

The retained experimental captures enabled consistent comparison between detection configurations.

However, the reduced number of independent dynamic observations limits conclusions regarding behavioural reproducibility, while the standalone architecture limits evaluation of inter-host firewall enforcement.

These limitations are considered within the subsequent experimental evaluations.
