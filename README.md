# Virtualized Lab Portfolio — Windows Workstation & Linux Server

A two-VM VirtualBox lab design and configuration record for practising network segmentation, host hardening, and remote administration in an isolated environment.

> **Lab-only scope:** All systems and addresses described here belong to a private training environment. Do not apply these configurations to systems you do not own or have explicit permission to administer.
>
> **Evidence status:** This repository currently contains configuration documentation only. No screenshots, command output, or test logs are committed, so the checks below are verification targets rather than published proof of execution.

## Objective

Document a small, defensible environment in which a Windows workstation and Ubuntu server can communicate over a host-only network while retaining separate NAT access for updates. The design minimises exposed services and uses key-based SSH and Network Level Authentication (NLA) for RDP.

## Scope and Architecture

```text
                        Host OS — VirtualBox
                    vNIC 192.168.1.1 (management)
                                │
                     vboxnet0 switch (host-only)
              192.168.1.0/24 · DHCP off · isolated
                ┌───────────────┴───────────────┐
                │                               │
          WIN-WS01                        LNX-SRV01
        192.168.1.114                   192.168.1.150
     Windows 11 Pro · RDP          Ubuntu 22.04 · SSH
        2 vCPU · 4 GB                  2 vCPU · 2 GB
```

| Component | Documented configuration |
|---|---|
| Virtualisation | VirtualBox; one Windows 11 Pro VM and one Ubuntu Server 22.04 LTS VM |
| Lab network | Host-only `192.168.1.0/24`; static guest addresses; no gateway on the host-only interface |
| Update path | A separate NAT adapter on each VM for outbound updates |
| Remote access | RDP on Windows and SSH on Ubuntu, restricted to the lab subnet |
| Out of scope | Physical LAN, Internet-facing services, production workloads, and third-party systems |

## Tools

`VirtualBox` · `Windows 11` · `Ubuntu Server 22.04` · `Netplan` · `UFW` · `Windows Defender Firewall` · `SSH` · `RDP / NLA`

## Methodology and Configuration Record

1. **Create the virtual machines** with the resources shown in the topology.
2. **Separate networking:** use host-only interfaces for lab traffic and NAT interfaces for outbound updates; do not configure a gateway on the host-only interfaces.
3. **Assign static lab addresses:** `.114` for WIN-WS01 and `.150` for LNX-SRV01.
4. **Apply host firewall policy:** default-deny inbound, then allow only the required remote-administration service from the lab subnet.
5. **Harden administration:** use individual accounts, key-based SSH with password and root login disabled, and RDP with NLA.
6. **Verify the design:** use the checklist below and retain the resulting output when the tests are performed.

### Ubuntu Netplan Reference

The documented lab interface configuration for LNX-SRV01 is:

```yaml
# NAT interface: outbound access via DHCP
enp0s3:
  dhcp4: true
# Host-only lab interface: no default gateway
enp0s8:
  addresses:
    - 192.168.1.150/24
```

Interface names must be checked on the actual VM before applying this reference. Applying Netplan is a privileged action and should be done only in the lab.

### Security Controls

**WIN-WS01**

- Windows Defender Firewall enabled with unsolicited inbound traffic blocked.
- RDP restricted to `192.168.1.0/24` and protected by NLA.
- Separate standard and administrative accounts; automatic updates enabled.

**LNX-SRV01**

- UFW default-deny inbound; SSH permitted only from `192.168.1.0/24`.
- SSH keys required; password authentication and direct root login disabled.
- sudo-based administration and unattended security updates.

## Verification Checklist

These checks require saved output before they can be treated as completed evidence:

- [ ] Confirm both guest addresses and routes on `192.168.1.0/24`.
- [ ] Confirm bidirectional ICMP connectivity between the two guests.
- [ ] Confirm SSH key authentication from WIN-WS01 to LNX-SRV01 and rejection of password authentication.
- [ ] Confirm host-to-Windows RDP with NLA.
- [ ] Confirm that unsolicited inbound connections are denied and only documented services are reachable.
- [ ] Confirm that the host-only interfaces have no unintended route outside the lab.

## Design Lessons

- Separating host-only and NAT interfaces provides lab connectivity without making the host-only subnet a route to the physical LAN.
- Default-deny firewall policy makes each permitted service an explicit, reviewable decision.
- Configuration documentation is not execution evidence; retaining sanitised command output and screenshots is necessary to substantiate test results.

## Next Steps

- Add dated, sanitised configuration and verification output for each completed check.
- Add screenshots only after capturing them, with a short caption stating what each image demonstrates.
- Consider a pfSense firewall VM and centralised logging as separate, documented extensions.
- Build the Wazuh monitoring lab only after this baseline has been verified.
