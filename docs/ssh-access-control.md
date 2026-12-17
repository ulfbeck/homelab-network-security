# SSH Access Control

## 1. Purpose

I use SSH to administer the Linux systems in my home lab from a Windows computer. The goal is to make administration easier while keeping LAB separate from HOME and reducing reliance on server passwords.

This document describes the administration setup established on 3–4 December 2026 and the configuration reviewed during the 11–15 December baseline. It does not describe completed SSH hardening.

## 2. Administration design

My administration computer is connected to HOME. Proxmox and the HOME interface of the Raspberry Pi router (`rtr-pi`) are reachable directly from this network. For systems in LAB, I use the router as an SSH jump host.

```mermaid
flowchart LR
    A[Windows admin computer] -->|SSH| P[Proxmox - HOME]
    A -->|SSH| R[rtr-pi - jump host]
    R -->|ProxyJump| D[dns-pi - LAB]
    R -->|ProxyJump| S[Ubuntu SOC - LAB]
    R -->|ProxyJump| K[Kali - LAB]
```

The SSH client establishes a connection through the jump host to the destination server. The destination SSH session is authenticated separately. ProxyJump does not require copying my private key to the router or enabling SSH agent forwarding.

This setup avoids opening general routed access from HOME to LAB. It does not make the router a dedicated management server: the router also provides firewall, routing and DHCP services. Its security and availability are therefore important for lab administration.

See [Architecture](architecture.md) and [Network segmentation](network-segmentation.md) for network design details.

## 3. SSH client configuration

I use the OpenSSH client on Windows. The client configuration is stored in `%USERPROFILE%\.ssh\config`.

| Alias | Destination | Connection path |
| --- | --- | --- |
| `proxmox` | Proxmox | Direct from HOME |
| `rtr-pi` | Router | Direct from HOME |
| `dns-pi` | Pi-hole server | Via rtr-pi |
| `soc` | Ubuntu SOC | Via rtr-pi |
| `kali` | Kali Linux | Via rtr-pi |
| `ai` | Ubuntu AI | Via rtr-pi; not verified during this baseline |

Example client configuration (account names are placeholders):

```sshconfig
Host rtr-pi
    HostName 192.168.0.10
    User <router-user>

Host soc
    HostName 192.168.10.145
    User <soc-user>
    ProxyJump rtr-pi
```

With these aliases, I can connect using commands such as `ssh soc` instead of entering the address and jump host each time. I also created a Windows Terminal shortcut that opens the five regular administration sessions together. The AI VM is excluded because it is normally stopped and its current address has not been verified.

## 4. Key-based authentication

I generated an Ed25519 key pair on my private Windows computer and protected the private key with a passphrase. I configured Windows OpenSSH Authentication Agent to manage access to the key.

The public key was added to the appropriate user's `authorized_keys` file on each of the five regular systems. The private key was not distributed to the servers.

| Component | Purpose |
| --- | --- |
| Private key | Proves possession of the user's authentication key |
| Public key | Allows the server to verify the user's authentication |
| Passphrase | Protects the private key file |
| SSH agent | Uses the unlocked key for authentication without repeated passphrase entry |
| Server host key | Allows the client to verify the server's identity |

Key-based access and the Windows Terminal workflow were reported working on all five regular systems. The December 3–4 work notes also record successful access after reboot. Password authentication was intentionally retained as a fallback pending recovery planning. SSH key authentication does not remove the need for privilege checks such as `sudo`.

## 5. Server configuration baseline

The December baseline used `sshd -T` to inspect the effective base settings of the active SSH servers.

| System | Public key authentication | Password authentication | PermitRootLogin |
| --- | --- | --- | --- |
| rtr-pi | yes | yes | without-password |
| dns-pi | yes | yes | without-password |
| Ubuntu SOC | yes | yes | prohibit-password |
| Kali | yes | yes | prohibit-password (operator-reported) |
| Proxmox | yes | yes | yes |
| Ubuntu AI | Not checked | Not checked | Not checked |

`without-password` and `prohibit-password` represent the same root-login restriction: password and keyboard-interactive authentication are disabled for root. They do not disable ordinary users' password authentication or prove that root can actually log in with a key.

The Proxmox settings allow direct root password SSH at the base configuration level. Actual login also depends on account state, other authentication settings, applicable Match rules and network access. No root password login test was performed during this baseline.

The main findings are SEC-05 (SSH password authentication) and SEC-13 (Proxmox root SSH settings). Risk ratings and remediation steps are maintained in the [Security findings register](security-findings.md) and [Remediation plan](remediation-plan.md).

## 6. Server identity and troubleshooting

During earlier work, SSH reported a changed server host key. This warning means the key presented by the server differs from the client's saved key. A rebuild may explain the change, but a warning can also indicate a connection to the wrong server.

On 3 December, a stale entry for the router was removed and SSH access was restored. Independent verification of the new router fingerprint was not documented. The reason for the change was not confirmed. In future, I should compare the fingerprint through a trusted connection or local console before accepting a replacement key.

A separate SSH failure during key distribution to Kali was caused by missing network configuration following a DHCP service failure. See [DNS and DHCP](dns-dhcp.md) for the incident and recovery. This illustrates why an SSH connection failure does not always mean there is a problem with SSH authentication.

## 7. Verification methods

| Command | Where | What it checks |
| --- | --- | --- |
| `ssh-add -l` | Windows | Keys currently available through the SSH agent |
| `ssh -o PreferredAuthentications=publickey -o PasswordAuthentication=no -o KbdInteractiveAuthentication=no dns-pi` | Windows | Key-based access to the destination; jump-host authentication must also be assessed separately |
| `sudo sshd -T` | Linux server | Effective base SSH server configuration |
| `sudo sshd -T -C user=<user>,host=<client-host>,addr=<client-ip>` | Linux server | Effective settings for a specified connection context, including relevant Match rules |
| `sudo ssh-keygen -lf /etc/ssh/ssh_host_ed25519_key.pub` | Trusted server console | Fingerprint of the server's Ed25519 host key |
| `systemctl is-active ssh` | Linux server | Whether the SSH service is currently running |

The connection-context check is a proposed follow-up, not a completed baseline test. The commands above describe verification methods; the full set was not run on every system.

## 8. Limitations and future hardening

- Successful key login does not prove that password login is disabled.
- The baseline did not evaluate all account-specific Match rules or perform negative password authentication tests.
- A dedicated recovery procedure for lost keys and SSH lockout has not been verified.
- Proxmox root SSH requires particular care because changes must preserve necessary management workflows and recovery access.
- AI guest SSH access and settings remain outside the verified scope.
- The jump host is also the network gateway; its compromise or failure can affect both security and administration.

Before changing SSH settings, I plan to verify key access, prepare recovery access and check the candidate configuration. After an approved change, a new key-based session must work and disallowed authentication methods must be rejected. Existing access should be kept until the new session is verified. See the [Remediation plan](remediation-plan.md) for the implementation sequence and dependencies.

## 9. Evidence references

| Evidence ID | Recorded content | Scope |
| --- | --- | --- |
| [17](../assets/screenshots/05-ssh-hardening/17-rtr-pi-ssh-authentication-baseline.png) | Router SSH authentication baseline (full `sshd -T` command visible) | Effective base configuration |
| [18](../assets/screenshots/05-ssh-hardening/18-proxmox-ssh-authentication-baseline.png) | Proxmox SSH authentication baseline | Effective base configuration |
| Historical, 3–4 December | Key distribution, SSH Agent, successful sessions and reboot checks | Internal work notes; original outputs require review |
| December baseline terminal checks | Remaining active Linux SSH settings | Recorded observations; Kali root setting reported by the operator |

The configuration screenshots do not prove successful key login or rejected password login. The linked screenshots are reviewed public copies; the historical notes are not. Private keys, passphrases, account identifiers and unnecessary fingerprints must not be published.

## 10. Related documentation

- [Architecture](architecture.md)
- [System baseline](system-baseline.md)
- [DNS and DHCP](dns-dhcp.md)
- [Security validation](security-validation.md)
- [Security findings](security-findings.md)
- [Remediation plan](remediation-plan.md)
