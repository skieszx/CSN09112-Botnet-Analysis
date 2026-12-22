# 02 – Analysis Tools and IDS Preparation

## 1. Overview

The analysis tools were verified across both virtual
machines to establish their suitability for network
traffic analysis and intrusion detection.

Wireshark and tcpdump were available on Ubuntu, while
Snort required installation. Both Wireshark and Snort
were already installed on the Windows virtual machine.

## 2. Software Inventory

| Software | Ubuntu 22.04.5 LTS | Windows 7 SP1 |
|----------|-------------------|---------------|
| Snort | 2.9.15.1 | 2.9.18.1 |
| Wireshark | 3.6.2 | 3.4.9 |
| tcpdump | 4.99.1 | N/A |

## 3. Snort Installation

During installation on Ubuntu, package retrieval initially
failed due to DNS resolution issues.

IP connectivity was confirmed through successful ICMP
requests to an external address. DNS resolution was
subsequently restored by configuring the nameserver
as 8.8.8.8, allowing the required packages to be retrieved.

Snort was successfully installed using the Ubuntu
package manager.

## 4. Snort Configuration

The following settings were recorded within
/etc/snort/snort.debian.conf:

| Parameter | Value |
|-----------|-------|
| HOME_NET | 192.168.10.0/24 |
| Interface | ens5 |

The main snort.conf file contained the default HOME_NET
value of 'any'. The effective network definition will
be verified during subsequent detection rule testing.

## 5. Configuration Validation

The Snort service was confirmed to be active and running
on Ubuntu.

The configuration was validated using the following
command:

    sudo snort -T -c /etc/snort/snort.conf -i ens5

Snort successfully validated the configuration and
initialised its detection engine and preprocessors.

Further testing is required to evaluate signature
effectiveness, alert generation and false positives.

## 6. Supporting Evidence

- [Ubuntu analysis tools](06-ubuntu-analysis-tools.png)
- [Windows Snort version](07-windows-snort-version.png)
- [Windows Wireshark version](08-windows-wireshark-version.png)
- [Ubuntu Snort configuration](09-ubuntu-snort-configuration.png)
- [Ubuntu Snort service status](10-ubuntu-snort-version.png)
- [Snort configuration validation](11-snort-validation.png)
