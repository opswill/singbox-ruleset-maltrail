# Generated security rule sets

## IPsum

Levels 1-8 are generated from one pinned `ipsum.txt` snapshot. Duplicate IPs are removed first, then each level is exactly collapsed into CIDRs. The build verifies that the collapsed address set is identical to the source address set, so no unrelated IP can be introduced.

| Level | Unique IPs | Published IP/CIDR entries | Entry reduction |
|---:|---:|---:|---:|
| 1 | 183,514 | 133,313 | 27.36% |
| 2 | 39,405 | 29,116 | 26.11% |
| 3 | 16,990 | 12,737 | 25.03% |
| 4 | 7,868 | 6,075 | 22.79% |
| 5 | 2,764 | 2,396 | 13.31% |
| 6 | 729 | 677 | 7.13% |
| 7 | 175 | 167 | 4.57% |
| 8 | 39 | 36 | 7.69% |

## Maltrail malware domains

The source is the official `maltrail-malware-domains.txt` derived from Maltrail Trails `malware/` content.

- Raw rows: 1,176,994
- Unique domains after exact de-duplication: 1,176,994
- Exact duplicate rows removed: 0
- Redundant child suffixes removed: 176,532
- Published `domain_suffix` entries: 1,000,462

Suffix compaction is label-aware: a child such as `a.example.com` is removed only when `example.com` itself exists in the source list. A string such as `badexample.com` is not considered a child of `example.com`.

## Source snapshots

- IPsum commit: `d004f01941a37f84506874e0d9cb2f41b875bb4d`
- Maltrail Trails release: `content-20261203-0903`
- sing-box source rule-set version: `2`

## Files

- `ipsum-level-1.txt` ... `ipsum-level-8.txt`
- `maltrail-malware-domains.txt`
- `maltrail-malware-domains-full.txt` (exact de-duplicated IOC inventory)
- `manifest.json`

## Compatibility aliases

- `maltrail_ip.txt` -> `ipsum-level-1.txt`
- `maltrail_domain.txt` -> exact de-duplicated `maltrail-malware-domains-full.txt` (legacy text compatibility)
