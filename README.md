# Operation DarkLeaf | DFIR Investigation Portfolio

A redacted, interactive digital forensics and incident response case study based on the fictional BrightLeaf Organics environment.

## Live demo

https://operation-darkleaf-investigation-three.vercel.app

## Run locally

Open `index.html` in a browser, or run:

```bash
python -m http.server 8000
```

Then visit `http://localhost:8000`.

## Demo contents

- Network forensics: TCP service discovery, cleartext FTP authentication, periodic HTTP communications.
- Authentication analysis: failed SSH attempts, accepted service-account login, sudo shell invocation and cron activity.
- Disk forensics: SHA-256 verification, FAT12 inspection and deleted manifest recovery.
- Correlated attack sequence with evidence confidence and timestamp limitations.
- MITRE ATT&CK mapping, risk register, Splunk detection idea and incident-response playbook.

## Evidence limitations

The SSH log does not record attempted password values, so identical-password use cannot be independently verified. FTP and SSH records share an account name, but exact credential reuse is not proven. The cron record shows a remote-command invocation; its response and payload outcome are unavailable. The recovered manifest references customer, payroll and VPN-key file categories, but those files are absent from the disk image. Successful exfiltration is not proven. PCAP-relative timestamps, SSH wall-clock timestamps and the manifest cannot be aligned into one verified chronology. Distinct observed network endpoints do not establish common operator attribution.

## Methodology disclosure

The original analysis used Python 3 standard-library parsers, PowerShell hashing and command-line log analysis. The challenge brief named Wireshark and Autopsy, but those graphical applications were not used in that analysis pass.

## Public-release safety

This public edition excludes the original PCAP, SSH log, disk image, raw evidence screenshots, FTP password, recovery flag and full decoded C2 domain. Exact infrastructure indicators are masked. Keep the complete challenge evidence and assessment submission private.

## Hosting and CI

The public demo is hosted on Vercel:

https://operation-darkleaf-investigation-three.vercel.app

The production URL has been checked over HTTP and its HTML matches the repository's `main` branch. GitHub Actions validates the static page and checks that private challenge indicators and raw evidence files are not published.

## Challenge report

The full graded submission contains challenge credentials, infrastructure indicators and the recovery flag. Keep that PDF and the original evidence private until grading is complete. The public repository contains only the redacted portfolio case study.
