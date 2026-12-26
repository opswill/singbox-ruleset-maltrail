# Generated security rule sets

## IPsum

Levels 1-8 are generated from one pinned `ipsum.txt` snapshot. Duplicate IPs are removed first, then each level is exactly collapsed into CIDRs. The build verifies that the collapsed address set is identical to the source address set, so no unrelated IP can be introduced.

| Level | Unique IPs | Published IP/CIDR entries | Entry reduction |
|---:|---:|---:|---:|
| 1 | 152,564 | 107,896 | 29.28% |
| 2 | 44,077 | 32,188 | 26.97% |
| 3 | 20,313 | 15,127 | 25.53% |
| 4 | 9,370 | 7,236 | 22.77% |
| 5 | 3,649 | 2,928 | 19.76% |
| 6 | 1,335 | 1,097 | 17.83% |
| 7 | 440 | 395 | 10.23% |
| 8 | 100 | 93 | 7.00% |

## Maltrail malware domains

The source is the official `maltrail-malware-domains.txt` derived from Maltrail Trails `malware/` content.

- Raw rows: 1,218,035
- Unique domains after exact de-duplication: 1,218,035
- Exact duplicate rows removed: 0
- Redundant child suffixes removed: 190,645
- Published `domain_suffix` entries: 1,027,390

Suffix compaction is label-aware: a child such as `a.example.com` is removed only when `example.com` itself exists in the source list. A string such as `badexample.com` is not considered a child of `example.com`.

## Source snapshots

- IPsum commit: `e4ec338b7d79deb81eaa3fb017496e6b065d9f84`
- Maltrail Trails release: `content-20261225-1919`
- sing-box source rule-set version: `2`

## Files

- `ipsum-level-1.txt` ... `ipsum-level-8.txt`
- `maltrail-malware-domains.txt`
- `maltrail-malware-domains-full.txt` (exact de-duplicated IOC inventory)
- `manifest.json`

## Compatibility aliases

- `maltrail_ip.txt` -> `ipsum-level-1.txt`
- `maltrail_domain.txt` -> exact de-duplicated `maltrail-malware-domains-full.txt` (legacy text compatibility)
