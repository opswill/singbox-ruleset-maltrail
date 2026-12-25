# Generated security rule sets

## IPsum

Levels 1-8 are generated from one pinned `ipsum.txt` snapshot. Duplicate IPs are removed first, then each level is exactly collapsed into CIDRs. The build verifies that the collapsed address set is identical to the source address set, so no unrelated IP can be introduced.

| Level | Unique IPs | Published IP/CIDR entries | Entry reduction |
|---:|---:|---:|---:|
| 1 | 149,931 | 105,328 | 29.75% |
| 2 | 44,193 | 32,436 | 26.60% |
| 3 | 20,013 | 15,048 | 24.81% |
| 4 | 9,437 | 7,301 | 22.63% |
| 5 | 3,906 | 3,147 | 19.43% |
| 6 | 1,421 | 1,154 | 18.79% |
| 7 | 453 | 390 | 13.91% |
| 8 | 106 | 97 | 8.49% |

## Maltrail malware domains

The source is the official `maltrail-malware-domains.txt` derived from Maltrail Trails `malware/` content.

- Raw rows: 1,217,285
- Unique domains after exact de-duplication: 1,217,285
- Exact duplicate rows removed: 0
- Redundant child suffixes removed: 190,556
- Published `domain_suffix` entries: 1,026,729

Suffix compaction is label-aware: a child such as `a.example.com` is removed only when `example.com` itself exists in the source list. A string such as `badexample.com` is not considered a child of `example.com`.

## Source snapshots

- IPsum commit: `1be60027c540cf57953ee1cbe9f5f20319cbdc38`
- Maltrail Trails release: `content-20261224-1931`
- sing-box source rule-set version: `2`

## Files

- `ipsum-level-1.txt` ... `ipsum-level-8.txt`
- `maltrail-malware-domains.txt`
- `maltrail-malware-domains-full.txt` (exact de-duplicated IOC inventory)
- `manifest.json`

## Compatibility aliases

- `maltrail_ip.txt` -> `ipsum-level-1.txt`
- `maltrail_domain.txt` -> exact de-duplicated `maltrail-malware-domains-full.txt` (legacy text compatibility)
