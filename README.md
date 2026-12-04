# Generated security rule sets

## IPsum

Levels 1-8 are generated from one pinned `ipsum.txt` snapshot. Duplicate IPs are removed first, then each level is exactly collapsed into CIDRs. The build verifies that the collapsed address set is identical to the source address set, so no unrelated IP can be introduced.

| Level | Unique IPs | Published IP/CIDR entries | Entry reduction |
|---:|---:|---:|---:|
| 1 | 184,367 | 133,262 | 27.72% |
| 2 | 38,837 | 28,166 | 27.48% |
| 3 | 17,135 | 12,441 | 27.39% |
| 4 | 7,582 | 6,062 | 20.05% |
| 5 | 2,436 | 2,159 | 11.37% |
| 6 | 571 | 541 | 5.25% |
| 7 | 113 | 108 | 4.42% |
| 8 | 30 | 27 | 10.00% |

## Maltrail malware domains

The source is the official `maltrail-malware-domains.txt` derived from Maltrail Trails `malware/` content.

- Raw rows: 1,184,108
- Unique domains after exact de-duplication: 1,184,108
- Exact duplicate rows removed: 0
- Redundant child suffixes removed: 177,564
- Published `domain_suffix` entries: 1,006,544

Suffix compaction is label-aware: a child such as `a.example.com` is removed only when `example.com` itself exists in the source list. A string such as `badexample.com` is not considered a child of `example.com`.

## Source snapshots

- IPsum commit: `2af0acf0faa00aa95adcaf5f869e81ff5fc55f68`
- Maltrail Trails release: `content-20261204-0818`
- sing-box source rule-set version: `2`

## Files

- `ipsum-level-1.txt` ... `ipsum-level-8.txt`
- `maltrail-malware-domains.txt`
- `maltrail-malware-domains-full.txt` (exact de-duplicated IOC inventory)
- `manifest.json`

## Compatibility aliases

- `maltrail_ip.txt` -> `ipsum-level-1.txt`
- `maltrail_domain.txt` -> exact de-duplicated `maltrail-malware-domains-full.txt` (legacy text compatibility)
