# Generated security rule sets

## IPsum

Levels 1-8 are generated from one pinned `ipsum.txt` snapshot. Duplicate IPs are removed first, then each level is exactly collapsed into CIDRs. The build verifies that the collapsed address set is identical to the source address set, so no unrelated IP can be introduced.

| Level | Unique IPs | Published IP/CIDR entries | Entry reduction |
|---:|---:|---:|---:|
| 1 | 182,153 | 132,330 | 27.35% |
| 2 | 38,418 | 28,187 | 26.63% |
| 3 | 16,564 | 12,566 | 24.14% |
| 4 | 6,788 | 5,713 | 15.84% |
| 5 | 2,113 | 1,907 | 9.75% |
| 6 | 513 | 479 | 6.63% |
| 7 | 108 | 103 | 4.63% |
| 8 | 22 | 19 | 13.64% |

## Maltrail malware domains

The source is the official `maltrail-malware-domains.txt` derived from Maltrail Trails `malware/` content.

- Raw rows: 1,184,387
- Unique domains after exact de-duplication: 1,184,387
- Exact duplicate rows removed: 0
- Redundant child suffixes removed: 177,614
- Published `domain_suffix` entries: 1,006,773

Suffix compaction is label-aware: a child such as `a.example.com` is removed only when `example.com` itself exists in the source list. A string such as `badexample.com` is not considered a child of `example.com`.

## Source snapshots

- IPsum commit: `9143d102ae9559e294664388d6171e47aa4ba21d`
- Maltrail Trails release: `content-20261204-2129`
- sing-box source rule-set version: `2`

## Files

- `ipsum-level-1.txt` ... `ipsum-level-8.txt`
- `maltrail-malware-domains.txt`
- `maltrail-malware-domains-full.txt` (exact de-duplicated IOC inventory)
- `manifest.json`

## Compatibility aliases

- `maltrail_ip.txt` -> `ipsum-level-1.txt`
- `maltrail_domain.txt` -> exact de-duplicated `maltrail-malware-domains-full.txt` (legacy text compatibility)
