# 09 – Replacement Environment

## 1. Objective

To establish and validate a replacement virtualised analysis environment following the unexpected removal of the university-provided Apporto infrastructure.

## 2. Environmental Change

On 23 December 2026, access to the CSN09112 Apporto environment became unavailable. Apporto Support subsequently confirmed that the ENU15 virtual machines had been removed following a request from the university administrators.

Following communication with the module leader, a standalone approach was adopted to continue the investigation.

Previously collected experimental evidence has been retained within Sections 01–08 of this repository.

## 3. Virtual Machine Configuration

A replacement virtual machine was created using Oracle VirtualBox.

| Component | Configuration |
|---|---|
| Hypervisor | Oracle VirtualBox |
| Virtual Machine | CSN09112-Analysis |
| Operating System | Windows Server 2022 Standard Evaluation |
| Architecture | 64-bit |
| Installation Type | Desktop Experience |
| Memory | 8192 MB |
| Virtual Processors | 4 |
| Virtual Disk | 80 GB |
| Initial Network Configuration | NAT |

## 4. Analysis Tools

The following tools were installed within the replacement environment.

| Tool | Purpose |
|---|---|
| Wireshark | Network traffic capture and protocol analysis |
| Npcap | Packet capture and loopback monitoring |
| Snort 2.9.20 | Intrusion detection and rule evaluation |

## 5. Installation and Troubleshooting

During installation, Snort encountered an application startup error
(0xc000007b).

Investigation confirmed that the required Npcap libraries were present. Adding the Npcap directory to the current command session's PATH resolved the startup issue.

The default Snort configuration also contained Linux-specific directory paths that were incompatible with the Windows environment.

A separate coursework configuration file was created using Windows directory paths and a local rules file. The original configuration was preserved.

## 6. Configuration Validation

### 6.1 Snort Version

The installed Snort version was verified using:

    snort.exe -V

The installed version was confirmed as Snort 2.9.20-WIN64 (Build 82).

### 6.2 Network Interfaces

Available network interfaces were identified using:

    snort.exe -W

| Interface | Description |
|---|---|
| 1 | Intel PRO/1000 MT Desktop Adapter |
| 2 | Npcap Loopback Adapter |

### 6.3 Configuration Testing

The custom Snort configuration was validated using:

    snort.exe -T -c C:\Snort\etc\coursework.conf

The following output confirmed successful configuration validation:

    Snort successfully validated the configuration!
    Snort exiting

This confirmed that Snort could initialise and parse the custom configuration. Detection accuracy and alert generation remain subject to experimental testing.

## 7. Environment Recovery and Limitations

A clean virtual machine snapshot was created following installation and configuration validation to establish a recovery point for subsequent experimentation.

The replacement environment differs from the original Apporto testbed in its operating system and network architecture. These differences will be considered when interpreting experimental results.

The initial NAT configuration was used during software installation. Network isolation and a replacement baseline remain to be verified before further experimental analysis.

## 8. Supporting Evidence

## 8. Supporting Evidence

- [Virtual Machine Configuration](42-windows-server-vm-configuration.png)
- [Clean Virtual Machine Snapshot](43-windows-server-clean-snapshot.png)
- [Wireshark Version](44-windows-server-wireshark-version.png)
- [Snort Version](45-windows-server-snort-version.png)
- [Snort Network Interfaces](46-windows-server-snort-interfaces.png)
- [Snort Configuration Validation](47-windows-server-snort-validation.png)
