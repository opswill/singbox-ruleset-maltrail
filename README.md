# Generated security rule sets

## IPsum

Levels 1-8 are generated from one pinned `ipsum.txt` snapshot. Duplicate IPs are removed first, then each level is exactly collapsed into CIDRs. The build verifies that the collapsed address set is identical to the source address set, so no unrelated IP can be introduced.

| Level | Unique IPs | Published IP/CIDR entries | Entry reduction |
|---:|---:|---:|---:|
| 1 | 152,376 | 105,297 | 30.90% |
| 2 | 39,871 | 29,210 | 26.74% |
| 3 | 16,971 | 12,456 | 26.60% |
| 4 | 7,748 | 5,996 | 22.61% |
| 5 | 3,146 | 2,742 | 12.84% |
| 6 | 1,148 | 1,081 | 5.84% |
| 7 | 282 | 266 | 5.67% |
| 8 | 30 | 27 | 10.00% |

## Maltrail malware domains

The source is the official `maltrail-malware-domains.txt` derived from Maltrail Trails `malware/` content.

- Raw rows: 1,203,686
- Unique domains after exact de-duplication: 1,203,686
- Exact duplicate rows removed: 0
- Redundant child suffixes removed: 180,890
- Published `domain_suffix` entries: 1,022,796

Suffix compaction is label-aware: a child such as `a.example.com` is removed only when `example.com` itself exists in the source list. A string such as `badexample.com` is not considered a child of `example.com`.

## Source snapshots

- IPsum commit: `39d85a521eb4571e5fa3a05d63326b504086460c`
- Maltrail Trails release: `content-20261215-1440`
- sing-box source rule-set version: `2`

## Files

- `ipsum-level-1.txt` ... `ipsum-level-8.txt`
- `maltrail-malware-domains.txt`
- `maltrail-malware-domains-full.txt` (exact de-duplicated IOC inventory)
- `manifest.json`

## Compatibility aliases

- `maltrail_ip.txt` -> `ipsum-level-1.txt`
- `maltrail_domain.txt` -> exact de-duplicated `maltrail-malware-domains-full.txt` (legacy text compatibility)
