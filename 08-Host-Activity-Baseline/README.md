# 08 – Host Activity Baseline

## 1. Objective

The objective of this investigation was to establish a
baseline of host activity across both virtual machines
prior to conducting botnet analysis.

Existing processes, listening ports, network services and
resource utilisation were examined to support the
identification of subsequent changes in host behaviour.

## 2. Experimental Methodology

Native operating system utilities were used to collect
host activity information from both virtual machines.

The supplied bot and controller applications were not
running during the baseline investigation.

| Operating System | Command | Purpose |
|------------------|---------|---------|
| Windows | tasklist | Identify running processes |
| Windows | netstat -ano | Identify network connections and associated PIDs |
| Windows | tasklist /svc | Associate processes with running services |
| Ubuntu | ps | Examine running processes and resource utilisation |
| Ubuntu | ss -tulpn | Identify listening sockets and associated processes |
| Ubuntu | systemctl | Verify selected running services |

## 3. Windows Host Analysis

### 3.1 Running Processes

The Windows process list contained operating system
components, background services and applications
associated with the existing laboratory environment.

Several instances of svchost.exe were observed,
hosting multiple Windows services.

Additional processes included hMailServer.exe,
TCPSVCS.EXE, tlntsvr.exe and VMware-related services.

### 3.2 Network Connections

The following selected TCP listening ports were
identified and correlated with process IDs and
service information.

| TCP Port | Associated Service | PID |
|----------|-------------------|-----|
| 21 | FTP | 1068 |
| 23 | Telnet | 1424 |
| 25 | SMTP | 1092 |
| 80 | HTTP (System) | 4 |
| 110 | POP3 | 1092 |
| 135 | RPC | 644 |
| 445 | SMB | 4 |
| 587 | Mail submission | 1092 |
| 3389 | Remote Desktop | 288 |

No established TCP connections were visible within
the recorded output.

No TCP listeners were observed within the coursework
port range of 5000–5010.

### 3.3 Running Services

Process and service correlation identified several
pre-existing network services, including FTP, Telnet,
mail services and Remote Desktop Services.

These services were recorded to distinguish existing
host behaviour from changes observed during subsequent
experiments.

## 4. Ubuntu Host Analysis

### 4.1 Running Processes

The 24 processes with the highest percentage memory
utilisation were examined.

| Process | CPU Usage | Memory Usage |
|---------|-----------|--------------|
| gnome-shell | 0.4% | 8.5% |
| Xorg | 0.1% | 4.4% |
| xdg-desktop-por | 0.0% | 3.1% |
| gnome-terminal- | 0.4% | 2.6% |
| gjs | 0.0% | 1.7% |

GNOME Shell recorded the highest memory utilisation
within the observed process list.

### 4.2 Listening Ports

The following selected listening sockets were identified.

| Port | Protocol | Process | Purpose |
|------|----------|---------|---------|
| 21 | TCP | vsftpd | FTP |
| 53 | TCP/UDP | systemd-resolved | DNS resolution |
| 80 | TCP | apache2 | HTTP |
| 631 | TCP | cupsd | Printing |
| 5353 | UDP | avahi-daemon | Multicast DNS |

The DNS resolver and printing service were bound to
loopback addresses, while FTP and HTTP were listening
on all IPv4 interfaces.

No TCP listening sockets were identified within the
port range of 5000–5010.

### 4.3 Running Services

The following selected services were confirmed as
active and running.

| Service | Status |
|---------|--------|
| Apache2 | Active |
| Avahi Daemon | Active |
| CUPS Browsed | Active |
| CUPS | Active |
| NetworkManager | Active |
| Snort | Active |
| systemd-resolved | Active |
| vsftpd | Active |

The Snort service was confirmed to be running.
Detection effectiveness will be evaluated during
subsequent IDS testing.

## 5. Comparative Analysis

Both operating systems contained pre-existing network
services capable of generating or receiving legitimate
network traffic.

Windows exhibited a wider range of TCP listening ports,
while Ubuntu contained services associated with web
hosting, file transfer, name resolution and printing.

The presence of listening sockets did not necessarily
indicate active network communication.

Neither host exhibited TCP listeners within the
coursework port range of 5000–5010 during the
baseline investigation.

These findings provide a reference for identifying
changes in processes, services and network sockets
during subsequent analysis.

## 6. Limitations

Host activity was recorded at individual points in time.
Short-lived processes and connections may therefore
have remained unobserved.

The Ubuntu process listing was restricted to the 24
highest memory-consuming processes, and service
inspection was restricted to selected services.

The Ubuntu socket inspection focused on listening
sockets and did not enumerate established connections.

Process IDs may also change following application
restarts or virtual machine reboots.

These limitations will be considered when comparing
subsequent experimental observations.

## 7. Supporting Evidence

- [Windows running processes](34-windows-baseline-processes.png)
- [Windows TCP connections](35-windows-baseline-tcp.png)
- [Windows UDP sockets](36-windows-baseline-udp.png)
- [Windows running services – Part 1](37-windows-baseline-services-01.png)
- [Windows running services – Part 2](38-windows-baseline-services-02.png)
- [Ubuntu running processes](39-ubuntu-baseline-processes.png)
- [Ubuntu listening sockets](40-ubuntu-baseline-connections.png)
- [Ubuntu running services](41-ubuntu-baseline-services.png)
