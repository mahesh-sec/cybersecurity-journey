# PCAP Analysis: 2026-11-10 Traffic Analysis Exercise

Source: malware-traffic-analysis.net (open the PCAP only; never run anything exported from it).

## Capture overview

- File: `2026-11-10-traffic-analysis-exercise.pcap`
- SHA256: `b52bd2a4ec9d747266206e10df01283197cc3e8ace8af20f1c1e5fb8f0b61533`
- First packet: 2026-11-10 23:49:52 UTC
- Last packet: 2026-11-11 01:54:53 UTC
- Duration: 02:05:01
- Packets: 30,182 (about 30.6 MB)
- Layer 3: IPv4 99.2% (29,941 packets), ARP 241, no IPv6
- Layer 4: TCP 95.9%, UDP 3.3% (996 packets)

### Protocol hierarchy (Wireshark export)

| Protocol | Packets | Notes |
|----------|---------|-------|
| TLS | 4,095 | 70.9% of all bytes |
| QUIC (UDP) | 214 | |
| DNS | 408 | |
| HTTP | 155 | includes one ~6 MB object parsed as MP4/ISOBMFF (19.8% of bytes) |
| HTML form URL encoded | 127 | POST traffic |
| Kerberos | 54 | |
| LDAP / CLDAP | 251 / 48 | |
| SMB2 | 549 | |
| DCE/RPC | 398 | includes SAMR, directory replication, endpoint mapper |
| NBNS | 86 | |
| Windows Browser Protocol | 213 | |
| Undecoded TCP "Data" | 646 | about 552 KB |
| Malformed packet | 1 | |

### First impressions

- Traffic is dominated by TLS by volume.
- Kerberos, LDAP, SMB2 and DCE/RPC suggest an Active Directory environment.
- Several items stand out and need checking (below).

## To investigate (Tuesday first pass)

- [ ] ~6 MB HTTP object (MP4/ISOBMFF): host, URL, content type, hash only
- [ ] 127 HTTP form POSTs: destination hosts and what they carry
- [ ] 646 undecoded TCP "Data" packets: ports and hosts
- [ ] TLS SNI list: unfamiliar domains
- [ ] 1 malformed packet: location in capture
- [ ] Identify domain controller, Windows client and username (Kerberos)

## Infected host

_To complete: IP, MAC, hostname, username._

## Timeline

| Time (UTC) | Event | Evidence |
|------------|-------|----------|
| | | |

## MITRE ATT&CK mapping

| Stage | Tactic | Technique (ID) | Evidence |
|-------|--------|----------------|----------|
| | | | |

## IOCs (defanged)

| Type | Value | Context |
|------|-------|---------|
| IP | | |
| Domain | | |
| URL | | |
| SHA256 | | |
| User-Agent | | |

## Screenshots

_Add Wireshark screenshots here (store them in `screenshots/`)._
