# 17 - Firewall Implementation and Evaluation

## Objective

To implement and evaluate a host-based firewall restriction using the network indicators identified during dynamic analysis and investigate its effectiveness within the standalone Windows Server environment.

The experiment also examines the limitations of port-based preventative controls when communication occurs through the local loopback interface.

## 1. Experimental Methodology

The experiment was conducted within the isolated Windows Server virtual machine following the completion of Snort detection rule development and evaluation.

The following procedure was adopted.

- Examine the existing firewall configuration.
- Identify relevant destination ports from previous experimental findings.
- Implement an outbound TCP restriction.
- Verify the effective firewall policy.
- Conduct controlled connectivity testing.
- Evaluate the effectiveness and limitations of the implemented restriction.

Temporary TCP listeners were used to generate benign connectivity tests independently of the coursework executables.

## 2. Experimental Environment

| Component | Configuration |
|-----------|---------------|
| Operating System | Windows Server 2022 |
| Virtualisation Platform | Oracle VirtualBox |
| Firewall | Windows Defender Firewall |
| Management Tools | Command Prompt and PowerShell |
| Network Environment | Isolated standalone virtual machine |
| Test Address | 127.0.0.1 |
| Protocol | TCP |
| Restricted Ports | 5000-5010 |
| Comparison Port | 8080 |

## 3. Existing Firewall Configuration

The existing firewall configuration was examined using the following commands.

```cmd
netsh advfirewall show allprofiles
```

```powershell
Get-NetFirewallProfile | Format-Table Name,Enabled,DefaultInboundAction,DefaultOutboundAction -AutoSize
```

### Results

| Parameter | Domain | Private | Public |
|-----------|--------|---------|--------|
| Firewall Enabled | Yes | Yes | Yes |
| Default Inbound Policy | Block | Block | Block |
| Default Outbound Policy | Allow | Allow | Allow |
| Allowed Connection Logging | Disabled | Disabled | Disabled |
| Dropped Packet Logging | Disabled | Disabled | Disabled |

All three firewall profiles were enabled.

The default outbound policy permitted connections unless an applicable restriction existed. This provided justification for introducing an explicit outbound restriction targeting the destination ports associated with the observed communication.

## 4. Firewall Rule Design

Previous dynamic analysis identified repeated TCP connection attempts targeting ports 5000 and 5001, followed by successful communication on port 5002.

The destination port range identified within the coursework specification was selected to maintain consistency with the custom Snort detection rules.

| Parameter | Value |
|-----------|-------|
| Rule Name | CSN09112 - Botnet Outbound Restriction |
| Direction | Outbound |
| Action | Block |
| Protocol | TCP |
| Local Address | Any |
| Remote Address | Any |
| Local Port | Any |
| Remote Port | 5000-5010 |
| Profile | Any |
| Enabled | Yes |

An outbound restriction was selected because the observed connection attempts originated from the client towards the listening controller.

The selected range provides coverage beyond the experimentally observed ports of 5000-5002.

## 5. Firewall Rule Implementation

The following command was executed with administrative privileges.

```cmd
netsh advfirewall firewall add rule name="CSN09112 - Botnet Outbound Restriction" dir=out action=block protocol=TCP remoteport=5000-5010 profile=any enable=yes
```

The newly created rule was inspected using the following command.

```cmd
netsh advfirewall firewall show rule name="CSN09112 - Botnet Outbound Restriction" verbose
```

### Results

The command returned a successful confirmation.

The subsequent inspection confirmed that the rule was enabled across the Domain, Private and Public firewall profiles and configured to block outbound TCP connections targeting destination ports 5000-5010.

## 6. Effective Policy Verification

The active firewall policy store was examined using PowerShell.

```powershell
Get-NetFirewallRule -PolicyStore ActiveStore -DisplayName 'CSN09112 - Botnet Outbound Restriction' | Format-List DisplayName,Enabled,Profile,Direction,Action,PrimaryStatus,Status
```

The associated port filter was examined separately.

```powershell
Get-NetFirewallRule -PolicyStore ActiveStore -DisplayName 'CSN09112 - Botnet Outbound Restriction' | Get-NetFirewallPortFilter | Format-List Protocol,LocalPort,RemotePort
```

### Results

| Parameter | Observed Value |
|-----------|----------------|
| Enabled | True |
| Profile | Any |
| Direction | Outbound |
| Action | Block |
| Primary Status | OK |
| Rule Parsing | Successful |
| Protocol | TCP |
| Local Port | Any |
| Remote Port | 5000-5010 |

The results confirmed that the restriction was present within the effective firewall policy and had been successfully parsed.

Practical connectivity testing was subsequently conducted to determine whether the restriction prevented communication.

## 7. Controlled Connectivity Testing

Two temporary TCP listeners were created using PowerShell to evaluate connectivity across a restricted and an unrestricted destination port.

| Destination Port | Purpose |
|------------------|---------|
| 5002 | Restricted destination port previously associated with controller communication |
| 8080 | Comparison port outside the restricted range |

Both listeners were bound to the IPv4 loopback address to reproduce the network addressing conditions observed during dynamic analysis.

```powershell
foreach ($port in 5002,8080) {
    $listener = [System.Net.Sockets.TcpListener]::new(
        [System.Net.IPAddress]::Loopback,
        $port
    )

    try {
        $listener.Start()

        Test-NetConnection -ComputerName 127.0.0.1 -Port $port -WarningAction SilentlyContinue |
            Format-List ComputerName,RemotePort,TcpTestSucceeded
    }

    finally {
        $listener.Stop()
    }
}
```

Each temporary listener was terminated following completion of the corresponding connectivity test.

## 8. Experimental Results

The following output was recorded.

```text
ComputerName     : 127.0.0.1
RemotePort       : 5002
TcpTestSucceeded : True

ComputerName     : 127.0.0.1
RemotePort       : 8080
TcpTestSucceeded : True
```

| Destination Address | Destination Port | Intended Outcome | Observed Outcome |
|---------------------|------------------|------------------|------------------|
| 127.0.0.1 | 5002 | Blocked | Successful |
| 127.0.0.1 | 8080 | Permitted | Successful |

The unrestricted comparison port permitted communication as anticipated.

The connection targeting TCP port 5002 also succeeded despite the presence of the outbound restriction.

The implemented firewall rule therefore failed to prevent the tested loopback connection.

## 9. Comparative Evaluation

The firewall results were compared with the findings obtained during previous detection experiments.

| Security Control | Experimental Result |
|------------------|---------------------|
| Initial Snort Detection Rules | 16 alerts |
| Refined Snort Detection Rules | 13 alerts |
| Refined Snort Baseline Testing | 0 alerts |
| Refined Snort Controlled Benign Testing | 0 alerts |
| Firewall Rule Implementation | Successful |
| Effective Firewall Policy Verification | Successful |
| Restricted Loopback Connection | Successful |
| Unrestricted Loopback Connection | Successful |
| Inter-host Firewall Enforcement | Unverified |

The Snort experiments demonstrated that the observed communication patterns could be identified through offline packet inspection.

The firewall experiment demonstrated that the selected restriction was insufficient to prevent the tested communication within the standalone environment.

These findings highlight the distinction between identifying suspicious network activity and successfully preventing it.

## 10. Critical Evaluation

The implementation and verification results initially indicated that the firewall restriction had been configured correctly.

However, practical connectivity testing established that a connection could still be initiated through the loopback interface on a restricted destination port.

Both endpoints operated within the same Windows Server instance. Consequently, communication remained within the local host and did not traverse an external network interface or separate network firewall.

This limitation is particularly relevant because the original bot and controller communications also occurred through the IPv4 loopback interface.

The experiment demonstrates the importance of evaluating security controls through practical testing. Administrative confirmation of successful rule creation provides insufficient evidence of effective traffic prevention.

The selected restriction also introduces a potential availability concern. Legitimate applications communicating over the same destination ports could be affected when the restriction is enforced.

## 11. Experimental Limitations

Several limitations were identified during the experiment.

- Both communicating endpoints operated within a single virtual machine.
- Connectivity testing was restricted to the IPv4 loopback interface.
- Inter-host firewall enforcement could not be evaluated within the standalone environment.
- Only two destination ports were tested.
- No equivalent connectivity measurement was recorded before rule implementation.
- Firewall connection logging was disabled.
- Port-based restrictions may affect legitimate applications using the same destination ports.
- The effectiveness of the restriction against alternative communication ports remains unverified.

These limitations prevent wider conclusions regarding the effectiveness of the implemented restriction within a distributed network environment.

## 12. Recommended Improvements

Further investigation could include the following measures.

- Conducting controlled connectivity experiments between separate isolated virtual machines.
- Recording connectivity measurements before and after firewall implementation.
- Implementing network-level restrictions through a dedicated firewall.
- Enabling dropped packet logging and examining recorded events.
- Evaluating application-specific firewall restrictions.
- Implementing application control policies.
- Combining network-based detection with host-based preventative controls.

These improvements would support a more comprehensive evaluation of mitigation effectiveness and potential disruption to legitimate activity.

## 13. Conclusion

An outbound TCP firewall restriction was implemented using network indicators identified during dynamic analysis.

The rule was successfully created and verified within the effective Windows Defender Firewall policy.

Controlled connectivity testing demonstrated that communication remained possible through the loopback interface on both restricted and unrestricted destination ports.

The experiment identified a limitation of the implemented mitigation approach within the standalone environment. Successful prevention of communication between separate network hosts remains unverified.

The findings support the use of complementary detection and prevention mechanisms within a layered security architecture.

## Supporting Evidence

### Screenshots

- [92 - Existing Firewall Configuration](92-existing-firewall-configuration.png)
- [93 - Outbound Firewall Restriction](93-outbound-firewall-restriction.png)
- [94 - Effective Firewall Policy Verification](94-firewall-effective-policy-verification.png)
- [95 - Firewall Connectivity Test](95-firewall-connectivity-test.png)

### Related Documentation

- [03 - Network Baseline](../03-Network-Baseline/)
- [05 - Network Isolation](../05-Network-Isolation/)
- [11 - Replacement Isolation and Baseline](../11-Replacement-Environment-Isolation/)
- [12 - Dynamic Analysis](../12-Dynamic-Analysis/)
- [14 - Behavioural Verification](../14-Behavioural-Verification/)
- [15 - Snort Detection Rules](../15-Snort-Detection-Rules/)
- [16 - Detection Evaluation and Rule Refinement](../16-Detection-Evaluation/)
