# Operation DarkLeaf — public case study

## Objective

Reconstruct a suspected compromise of the fictional BrightLeaf Organics environment by correlating a packet capture, an SSH authentication log and a FAT12 disk image.

## Key findings

### Network evidence
- 62 packets were parsed from the supplied capture.
- Twelve TCP SYN probes targeted the host; TCP/21, TCP/22 and TCP/445 returned SYN-ACK responses.
- An FTP session authenticated `backup_svc` and exposed a `PASS` command in cleartext. The password is withheld.
- An internal host made 15 periodic HTTP requests to an external endpoint, averaging approximately 19.99 seconds between requests.
- A custom HTTP header contained a Base64-encoded domain indicator. The decoded value is withheld.

### Authentication evidence
- Ten failed SSH password attempts targeted ten distinct usernames from one source.
- A subsequent password login for `backup_svc` was accepted.
- The account invoked `sudo /bin/bash` as root.
- A root crontab edit and a later scheduled remote-command invocation were logged.
- Attempted password values are absent from the log. The pattern is consistent with password spraying, but identical-password use cannot be independently verified.

### Disk evidence
- The 4 MiB disk image was identified as FAT12.
- Its SHA-256 digest matched the expected challenge reference.
- A deleted 240-byte staging manifest was recovered from an intact FAT12 cluster chain.
- The manifest references customer, payroll and VPN-key file categories.
- Those files are not embedded in the disk image. Successful exfiltration is not proven.

## Correlated sequence

1. Network reconnaissance identified reachable services.
2. A plaintext FTP login exposed a service-account credential.
3. SSH logs showed a multi-account failure pattern followed by a successful service-account login.
4. The account invoked a root shell.
5. Root cron activity recorded a remote-command invocation.
6. The packet capture showed periodic outbound HTTP communications.
7. A deleted disk manifest referenced sensitive data categories.

This is a correlated event sequence, not a single verified wall-clock chronology. PCAP timestamps are capture-relative, the authentication log uses wall-clock timestamps, and the manifest has no reliable timestamp. The scan source, FTP/beacon host and external SSH/C2 endpoint are distinct observed addresses. Common operator attribution is not established.

## Primary risks and treatment

| Risk | Recommended treatment |
|---|---|
| Plaintext FTP | Retire FTP, use SFTP and rotate the exposed credential. |
| Password-only remote access | Require phishing-resistant MFA for remote administration. |
| Excessive sudo rights | Apply least privilege and remove shell-level sudo from service accounts. |
| Scheduled remote command | Preserve evidence, validate cron entries and monitor privileged task changes. |
| Periodic HTTP beaconing | Monitor request cadence and restrict unapproved egress. |
| Potential data staging | Verify access and transfer records; do not assume exfiltration. |

## Primary control

Require phishing-resistant multi-factor authentication for all remote administrative access, including SSH. This addresses the observed password-only remote-login path. It does not replace retiring plaintext FTP, rotating exposed credentials, reducing sudo rights and monitoring scheduled tasks.

## Methodology disclosure

The original analysis used custom Python 3 standard-library parsers, PowerShell hashing and command-line log analysis. Wireshark and Autopsy were named in the challenge brief but were not used in that analysis pass. Original evidence files and raw screenshots are excluded from this public copy.
