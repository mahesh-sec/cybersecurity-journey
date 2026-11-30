## Capture overview
- File: 2026-11-10-traffic-analysis-exercise.pcap
- SHA256: b52bd2a4ec9d747266206e10df01283197cc3e8ace8af20f1c1e5fb8f0b61533
- First packet: 2026-11-10 23:49:52 UTC | Last packet: 2026-11-11 01:54:53 UTC
- Duration: 02:05:01 | Packets: 30,182 | Size: ~30.6 MB
- Layer 3: IPv4 99.2% (29,941), ARP 241, no IPv6
- Top protocols: TLS 4,095 pkts (70.9% of bytes), UDP 996 (QUIC 214),
  DNS 408, HTTP 155, Kerberos 54, NBNS 86, Browser protocol 213
- Looks like an Active Directory network: Kerberos, LDAP/CLDAP, SMB2,
  DCE/RPC (SAMR, Directory Replication), NetBIOS

## To investigate (Tuesday first pass)
- [ ] ~6 MB HTTP object (MP4/ISOBMFF): host, URL, content type, hash only
- [ ] 127 HTTP form POSTs: destination hosts and what they carry
- [ ] 646 undecoded TCP "Data" packets: ports and hosts
- [ ] TLS SNI list: unfamiliar domains
- [ ] 1 malformed packet: location
- [ ] Identify DC, Windows client, and username (Kerberos)
