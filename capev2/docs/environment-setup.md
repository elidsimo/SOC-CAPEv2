

# CAPEv2 Sandbox - Environment Setup



## 1. Objective



Design a local malware analysis laboratory using CAPEv2,

with planned integration into a Wazuh SOC.



## 2. Project Constraints



- Local infrastructure only.

- No cloud hosting.

- No containerization.

- Isolated analysis network.

- Safe and controlled test files.



## 3. Host Environment



| Component | Specification |

|---|---|

| Host OS | Windows 11 Pro |

| CPU | Intel Core i5-8350U |

| RAM | 16 GB |

| Hypervisor | VirtualBox 7.2.24 |



## 4. Virtual Machines



| Component | CAPE Server | Analysis Guest |

|---|---|---|

| OS | Ubuntu Server 24.04.5 LTS | Windows 10 Pro 22H2 |

| Hostname | cape-server | CAPE-WIN10 |

| RAM | 6 GB | 4 GB |

| CPU | 2 vCPU | 2 vCPU |

| Virtual disk | 100 GB | 60 GB |

| Internal IP | 192.168.100.1 | 192.168.100.10 |



## 5. Architecture



```mermaid

flowchart TD

    HOST["Windows 11 Host - VirtualBox"]

    HOST --> UBUNTU["Ubuntu Server"]

    HOST --> WINDOWS["Windows 10 Pro"]

    UBUNTU --- NET["CAPE-ISOLATED Network"]

    WINDOWS --- NET

    UBUNTU -.-> NAT["NAT - Administration"]

```



## 6. Technical Challenges



- Nested hardware virtualization was unavailable.

- QEMU software emulation (TCG) was tested.

- CPU lockups occurred during Windows boot under QEMU.

- Two independent VirtualBox VMs were selected

  as an alternative architecture.

- CAPEv2 hypervisor management compatibility

  remains to be validated.



## 7. Security Configuration



- Dedicated VirtualBox internal network.

- Static IPv4 addresses.

- No default gateway on the analysis guest.

- IPv4 and IPv6 forwarding disabled on Ubuntu.

- UFW firewall enabled.

- SSH restricted to the administration interface.

- Windows Defender and real-time protection enabled.



## 8. Network Validation



| Test | Result |

|---|---|

| Windows to Ubuntu ICMP | Passed - 0% packet loss |

| Windows to Ubuntu SSH | Blocked |

| Windows to external HTTPS | Blocked |

| Windows default route | Absent |

| Ubuntu IP forwarding | Disabled |

| Ubuntu administration SSH | Operational |



## 9. Recovery Snapshots



- Ubuntu-Clean-Base

- Windows-Clean-Base



These snapshots provide recovery points created

before the analysis network configuration.



## 10. Current Status



- [x] Host environment preparation

- [x] Ubuntu Server installation

- [x] Windows guest installation

- [x] Recovery snapshots

- [x] Internal network configuration

- [x] Firewall configuration

- [x] Initial network security tests

- [ ] Windows license activation

- [ ] CAPEv2 hypervisor management validation

- [ ] CAPEv2 installation

- [ ] Safe behavioral analysis tests

- [ ] Wazuh integration



## 11. Security Notice



The laboratory is experimental. Initial network tests

do not guarantee complete malware containment.



Only harmless test files will be used until the

architecture and isolation have been fully validated.




