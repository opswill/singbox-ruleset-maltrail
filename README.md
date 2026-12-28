# Generated security rule sets

## IPsum

Levels 1-8 are generated from one pinned `ipsum.txt` snapshot. Duplicate IPs are removed first, then each level is exactly collapsed into CIDRs. The build verifies that the collapsed address set is identical to the source address set, so no unrelated IP can be introduced.

| Level | Unique IPs | Published IP/CIDR entries | Entry reduction |
|---:|---:|---:|---:|
| 1 | 153,868 | 106,327 | 30.90% |
| 2 | 44,084 | 32,324 | 26.68% |
| 3 | 21,570 | 16,108 | 25.32% |
| 4 | 9,986 | 7,784 | 22.05% |
| 5 | 3,942 | 3,178 | 19.38% |
| 6 | 1,404 | 1,175 | 16.31% |
| 7 | 488 | 427 | 12.50% |
| 8 | 113 | 100 | 11.50% |

## Maltrail malware domains

The source is the official `maltrail-malware-domains.txt` derived from Maltrail Trails `malware/` content.

- Raw rows: 1,255,483
- Unique domains after exact de-duplication: 1,255,483
- Exact duplicate rows removed: 0
- Redundant child suffixes removed: 201,624
- Published `domain_suffix` entries: 1,053,859

Suffix compaction is label-aware: a child such as `a.example.com` is removed only when `example.com` itself exists in the source list. A string such as `badexample.com` is not considered a child of `example.com`.

## Source snapshots

- IPsum commit: `5bad65c47093467740e915723ef4cc89f15c3eb2`
- Maltrail Trails release: `content-20261227-2253`
- sing-box source rule-set version: `2`

## Files

- `ipsum-level-1.txt` ... `ipsum-level-8.txt`
- `maltrail-malware-domains.txt`
- `maltrail-malware-domains-full.txt` (exact de-duplicated IOC inventory)
- `manifest.json`

## Compatibility aliases

- `maltrail_ip.txt` -> `ipsum-level-1.txt`
- `maltrail_domain.txt` -> exact de-duplicated `maltrail-malware-domains-full.txt` (legacy text compatibility)
