# Generated security rule sets

## IPsum

Levels 1-8 are generated from one pinned `ipsum.txt` snapshot. Duplicate IPs are removed first, then each level is exactly collapsed into CIDRs. The build verifies that the collapsed address set is identical to the source address set, so no unrelated IP can be introduced.

| Level | Unique IPs | Published IP/CIDR entries | Entry reduction |
|---:|---:|---:|---:|
| 1 | 156,292 | 105,641 | 32.41% |
| 2 | 40,591 | 29,815 | 26.55% |
| 3 | 18,231 | 13,649 | 25.13% |
| 4 | 7,959 | 6,370 | 19.96% |
| 5 | 3,312 | 2,993 | 9.63% |
| 6 | 1,215 | 1,179 | 2.96% |
| 7 | 300 | 292 | 2.67% |
| 8 | 50 | 47 | 6.00% |

## Maltrail malware domains

The source is the official `maltrail-malware-domains.txt` derived from Maltrail Trails `malware/` content.

- Raw rows: 1,195,088
- Unique domains after exact de-duplication: 1,195,088
- Exact duplicate rows removed: 0
- Redundant child suffixes removed: 179,918
- Published `domain_suffix` entries: 1,015,170

Suffix compaction is label-aware: a child such as `a.example.com` is removed only when `example.com` itself exists in the source list. A string such as `badexample.com` is not considered a child of `example.com`.

## Source snapshots

- IPsum commit: `9bdb6ea99eebc52d07700a334055d524967b9914`
- Maltrail Trails release: `content-20261210-0409`
- sing-box source rule-set version: `2`

## Files

- `ipsum-level-1.txt` ... `ipsum-level-8.txt`
- `maltrail-malware-domains.txt`
- `maltrail-malware-domains-full.txt` (exact de-duplicated IOC inventory)
- `manifest.json`

## Compatibility aliases

- `maltrail_ip.txt` -> `ipsum-level-1.txt`
- `maltrail_domain.txt` -> exact de-duplicated `maltrail-malware-domains-full.txt` (legacy text compatibility)
