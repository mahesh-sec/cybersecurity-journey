# Detection Checklist

_Draft skeleton. To be completed Saturday from the IOCs in `pcap-analysis.md`._

Think defender first: where would each indicator have been caught?

## Network detections
| Detection | IOC targeted | ATT&CK technique | Likely false positives |
|-----------|--------------|------------------|------------------------|
| DNS query to C2 domain | | | |
| Egress block to C2 IP | | | |

## Host detections
| Detection | IOC targeted | ATT&CK technique | Likely false positives |
|-----------|--------------|------------------|------------------------|
| File hash blocklist | | | |

## Splunk searches
```spl
# 1. DNS lookup of C2 domain
# 2. HTTP request to bad URL
# 3. File hash match
```
