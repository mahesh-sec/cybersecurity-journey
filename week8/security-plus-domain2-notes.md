# Security+ SY0-701: Vulnerabilities and Indicators of Malicious Activity

Source: Professor Messer SY0-701 course (vulnerability types, Indicators of Compromise).

## Vulnerability types

| Type | Key idea |
|------|----------|
| Zero-day | Unknown to the vendor, so no patch exists yet |
| Misconfiguration | Default credentials, open ports, overly permissive settings |
| Supply chain | Compromise through a vendor, library, update or service provider |
| Operating system | Unpatched OS flaws, end-of-life systems |
| Hardware | Firmware flaws, end-of-life or legacy hardware |
| Virtualization | VM escape, resource reuse, VM sprawl |
| Cloud-specific | Shared responsibility gaps, exposed storage, weak IAM |
| Mobile device | Jailbreaking/rooting, sideloading apps |

Optional (same section): memory injection, buffer overflow, race conditions, malicious updates.
Already covered in labs: SQL injection, cross-site scripting (DVWA, PortSwigger).

## Indicators of malicious activity

- Account lockout
- Concurrent session usage
- Blocked content
- Impossible travel
- Resource consumption
- Resource inaccessibility
- Out-of-cycle logging
- Published / documented
- Missing logs

## Link to my own work

_Add one line per vulnerability type naming a lab you did that shows it, and one line per indicator naming where it would appear in a Splunk log._

## IOC vs indicator of malicious activity

- **IOC:** a concrete observable of compromise (file hash, IP, domain, URL).
- **Indicator of malicious activity (Security+):** a behavioural sign that something is wrong (impossible travel, lockouts, resource spikes).
