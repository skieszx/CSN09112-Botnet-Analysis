# 13 - Static Analysis

## Objective

The objective of this investigation was to examine the supplied bot agent and controller executables without executing them, identify their structural characteristics and establish whether findings from the preceding dynamic analysis could be independently corroborated.

The investigation focused on file identification, cryptographic hashing, executable metadata, digital signatures, assembly characteristics and embedded string analysis.

## Analysis Environment

| Component | Configuration |
|---|---|
| Operating system | Windows Server 2022 Standard Evaluation |
| Virtualisation platform | Oracle VirtualBox |
| Analysis method | Static analysis |
| Hashing utility | CertUtil |
| Metadata analysis | Windows PowerShell |
| Assembly analysis | .NET System.Reflection |
| String analysis | ASCII and UTF-16LE |
| Investigation date | 24 December 2026 |

All examinations were conducted without executing the supplied applications during the static analysis phase.

## 1. File Identification and Integrity Verification

The investigation commenced by identifying both supplied executables and recording their respective file sizes.

The following commands were used:

```cmd
dir
certutil -hashfile b.exe SHA256
certutil -hashfile c.exe SHA256
```

### File Characteristics

| Attribute | Bot Agent | Controller |
|---|---|---|
| Filename | b.exe | c.exe |
| File size | 86,016 bytes | 749,568 bytes |
| Size in KiB | 84 KiB | 732 KiB |
| File extension | .exe | .exe |
| Hashing algorithm | SHA-256 | SHA-256 |
| Hash calculation | Successful | Successful |

The calculated SHA-256 values were recorded within supporting evidence screenshot 70.

These values provide an integrity reference for subsequent investigations and allow changes to the original samples to be identified through repeated hash comparisons.

The controller executable was approximately 8.71 times larger than the bot agent.

The difference in file size may reflect differences in application functionality, embedded resources or dependencies. File size alone is insufficient to establish the underlying cause.

## 2. Executable Metadata Analysis

Windows PowerShell was used to examine the version information embedded within both executables.

The following command was used:

```powershell
Get-Item .\b.exe,.\c.exe | ForEach-Object {
    $_.VersionInfo | Format-List FileName,
    FileDescription,CompanyName,ProductName,
    FileVersion,ProductVersion,OriginalFilename,
    LegalCopyright
}
```

### Metadata Results

| Attribute | b.exe | c.exe |
|---|---|---|
| Original filename | bot.exe | controller.exe |
| File version | 0.0.0.0 | 0.0.0.0 |
| Product version | 0.0.0.0 | 0.0.0.0 |
| File description | Empty | Empty |
| Company name | Empty | Empty |
| Product name | Empty | Empty |
| Legal copyright | Empty | Empty |

### Interpretation

The original filename attributes identified the applications as bot.exe and controller.exe respectively.

These findings corroborated the application roles observed during dynamic analysis, despite the abbreviated filenames supplied within the coursework archive.

Both executables contained limited descriptive metadata and lacked identifiable publisher information within the examined version resources.

### Version Discrepancy

A discrepancy was identified between the embedded executable metadata and the application output recorded during dynamic analysis.

| Application | Embedded Version | Runtime Version |
|---|---|---|
| Bot agent | 0.0.0.0 | 9.0 |
| Controller | 0.0.0.0 | 9.0 |

Both applications displayed Version 9.0 during execution despite their embedded file and product versions reporting 0.0.0.0.

This demonstrates that runtime version information may be maintained independently of executable version resources.

Consequently, executable metadata should be corroborated through additional analysis techniques when identifying application versions.

## 3. Digital Signature Verification

Authenticode signature verification was conducted to determine whether either executable contained a recognised digital signature.

The following PowerShell command was used:

```powershell
Get-AuthenticodeSignature .\b.exe,.\c.exe |
Format-List Path,Status,StatusMessage,SignerCertificate
```

### Verification Results

| Attribute | b.exe | c.exe |
|---|---|---|
| Signature status | NotSigned | NotSigned |
| Signer certificate | None | None |
| Authenticated publisher | Unavailable | Unavailable |

Neither executable contained an Authenticode digital signature.

Consequently, publisher identity and file integrity could not be authenticated through Authenticode verification.

The previously calculated SHA-256 hashes provide a reference for detecting subsequent file modifications. However, independently calculated hashes cannot establish the authenticity of the original publisher.

The absence of a digital signature alone does not establish malicious intent, particularly within the context of custom-developed educational software.

## 4. Executable Format and Assembly Identification

The .NET System.Reflection namespace was used to inspect the assembly metadata associated with both executable files.

The following method was used:

```powershell
Get-Item .\b.exe,.\c.exe | ForEach-Object {
    [System.Reflection.AssemblyName]::GetAssemblyName(
        $_.FullName
    ) | Format-List Name,Version,
    ProcessorArchitecture,FullName
}
```

### Assembly Characteristics

| Attribute | b.exe | c.exe |
|---|---|---|
| Assembly name | bot | controller |
| Assembly version | 0.0.0.0 | 0.0.0.0 |
| Processor architecture | MSIL | MSIL |
| Culture | Neutral | Neutral |
| Public key token | null | null |
| Managed .NET assembly | Yes | Yes |

Both executables were successfully identified as managed .NET assemblies containing Microsoft Intermediate Language (MSIL).

The assembly names provided additional corroboration of the respective application roles identified through executable metadata and dynamic analysis.

The null public key token indicates that neither assembly reported a strong-name public key token.

Strong-name identification and Authenticode signature verification represent separate mechanisms and were considered independently throughout the investigation.

## 5. Embedded String Analysis

Following identification of the executable structure, a targeted string investigation was conducted using application-layer messages previously identified within the independently captured network traffic.

The objective was to establish whether the observed communication strings were stored directly within either executable in a readable representation.

### Search Methodology

Both executable files were examined using a read-only PowerShell string search.

The following representations were examined:

- ASCII
- UTF-16 Little Endian
- UTF-16 Little Endian with a one-byte alignment offset

The investigation examined the following strings previously identified within TCP Stream 11.

| Search Term | Source |
|---|---|
| `isthisit` | Initial application request |
| `showit` | Secondary application request |
| `Thanks. Here it is` | Initial application response |
| `FOX` | Initial application response |

### Search Results

| Search Term | b.exe | c.exe |
|---|---|---|
| `isthisit` | False | False |
| `showit` | False | False |
| `Thanks. Here it is` | False | False |
| `FOX` | False | False |

None of the four application-layer strings were identified within either executable using the tested representations.

### Interpretation

The absence of directly readable strings contrasts with the plaintext application messages previously observed during dynamic analysis.

Several possible explanations exist:

- Runtime generation of application messages.
- Storage within encoded resources.
- Compressed application resources.
- String obfuscation.
- Construction of messages from smaller components.
- Retrieval of information from another source during execution.

The available evidence is insufficient to establish which mechanism was responsible.

The negative search results do not independently demonstrate that encryption or obfuscation was implemented.

These findings highlight a limitation of conventional plaintext string analysis and demonstrate the value of combining static and dynamic investigation techniques.

## 6. Positive Control Experiment

A positive control experiment was conducted to evaluate the effectiveness of the embedded string search methodology.

Previously identified executable metadata was selected because its presence had already been independently established during the metadata investigation.

The original filename attributes and version information were examined using the same search methodology applied to the application-layer messages.

### Expected Results

| Search Term | b.exe | c.exe |
|---|---|---|
| `bot.exe` | True | False |
| `controller.exe` | False | True |
| `0.0.0.0` | True | True |

### Observed Results

| Search Term | b.exe | c.exe |
|---|---|---|
| `bot.exe` | True | False |
| `controller.exe` | False | True |
| `0.0.0.0` | True | True |

All six observed outcomes matched their expected results.

### Evaluation

The positive control demonstrated that the search methodology was capable of identifying known embedded strings and distinguishing between the two executable files.

This increased confidence in the earlier negative search results by reducing the likelihood of a general failure within the string search implementation.

However, the successful identification of metadata strings does not establish that every possible string representation can be recovered using this method.

Alternative storage formats and runtime-generated information remain potential limitations.

## 7. Comparison Between Static and Dynamic Analysis

The findings from both investigations were compared to determine which characteristics could be independently corroborated.

| Characteristic | Dynamic Analysis | Static Analysis | Outcome |
|---|---|---|---|
| Bot identity | Bot application observed | Assembly name and original filename | Corroborated |
| Controller identity | Controller application observed | Assembly name and original filename | Corroborated |
| Application version | 9.0 | 0.0.0.0 | Discrepancy identified |
| Application messages | Readable network payloads | No matching literal strings identified | Further investigation required |
| Executable architecture | Not established | Managed .NET assemblies | Additional finding |
| Digital signatures | Not established | Both unsigned | Additional finding |
| File integrity | Not established | SHA-256 references recorded | Additional finding |

The comparison demonstrates that static analysis was capable of corroborating application identities and identifying additional characteristics that were unavailable through network traffic analysis alone.

Dynamic analysis provided greater visibility into runtime communications and application behaviour.

The combined approach established a more comprehensive understanding of the supplied applications.

## 8. Implications for Detection and Mitigation

The findings identified several potential opportunities for defensive monitoring.

### File-based Identification

The calculated SHA-256 hashes provide specific identifiers for the examined samples.

Hash-based identification can support detection of identical files. However, modifications to the executable contents would produce different hash values and potentially prevent exact-match identification.

### Metadata-based Identification

Original executable filenames and assembly attributes provide additional information that may support host-based investigation.

These characteristics should be treated as supporting evidence because executable metadata can be modified and may also occur within legitimate applications.

### Network-based Identification

Readable application-layer messages were observed within network traffic despite being absent from the tested executable string representations.

This demonstrates the potential value of network-based intrusion detection alongside host-based identification.

Network signatures derived from independently observed application-layer characteristics will be evaluated during subsequent IDS development.

## 9. Limitations

The static investigation was limited to file properties, cryptographic hashes, Authenticode verification, assembly metadata and targeted string searches.

The investigation did not establish the complete internal implementation of either application.

The string analysis was restricted to selected representations and known network communication strings.

Consequently, the investigation cannot exclude alternative encodings, compressed resources, dynamically constructed information or other storage mechanisms.

The original executable hashes also require a trusted external reference before publisher authenticity can be established independently.

## 10. Conclusion

Static analysis successfully identified both supplied executables as unsigned managed .NET assemblies.

The original filenames and assembly names corroborated the application roles previously identified during dynamic analysis.

A discrepancy was identified between the embedded version information and the runtime application versions.

Targeted string analysis failed to identify the selected application-layer messages within either executable, despite their presence within the independently captured network traffic.

A positive control experiment successfully identified known embedded metadata using the same search methodology.

The investigation demonstrated the complementary benefits of static and dynamic analysis and established additional evidence to inform subsequent behavioural verification and intrusion detection development.

## Supporting Evidence

- [70 - File Identification and SHA-256 Hashes](70-file-identification-hashes.png)
- [71 - Executable Metadata](71-executable-metadata.webp)
- [72 - Digital Signature Verification](72-digital-signature-verification.webp)
- [73 - Executable Format and Assembly Identification](73-executable-format.webp)
- [74 - Embedded String Verification](74-embedded-string-verification.webp)
- [75 - Static Analysis Positive Control](75-static-analysis-validation.webp)

## Related Investigations

- [12 - Dynamic Analysis](../12-Dynamic-Analysis/)
- [TCP Stream Analysis](../12-Dynamic-Analysis/67-tcp-stream-analysis.png)
- [Individual Packet Examination](../12-Dynamic-Analysis/68-packet-details.png)
