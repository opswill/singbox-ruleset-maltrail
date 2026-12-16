# Generated security rule sets

## IPsum

Levels 1-8 are generated from one pinned `ipsum.txt` snapshot. Duplicate IPs are removed first, then each level is exactly collapsed into CIDRs. The build verifies that the collapsed address set is identical to the source address set, so no unrelated IP can be introduced.

| Level | Unique IPs | Published IP/CIDR entries | Entry reduction |
|---:|---:|---:|---:|
| 1 | 150,244 | 102,477 | 31.79% |
| 2 | 39,779 | 29,113 | 26.81% |
| 3 | 17,466 | 13,061 | 25.22% |
| 4 | 8,484 | 6,671 | 21.37% |
| 5 | 3,640 | 3,153 | 13.38% |
| 6 | 1,141 | 1,024 | 10.25% |
| 7 | 270 | 237 | 12.22% |
| 8 | 60 | 56 | 6.67% |

## Maltrail malware domains

The source is the official `maltrail-malware-domains.txt` derived from Maltrail Trails `malware/` content.

- Raw rows: 1,204,057
- Unique domains after exact de-duplication: 1,204,057
- Exact duplicate rows removed: 0
- Redundant child suffixes removed: 180,913
- Published `domain_suffix` entries: 1,023,144

Suffix compaction is label-aware: a child such as `a.example.com` is removed only when `example.com` itself exists in the source list. A string such as `badexample.com` is not considered a child of `example.com`.

## Source snapshots

- IPsum commit: `a1c5e4ae9a9bd70471e22f4669dd6f1d4122a043`
- Maltrail Trails release: `content-20261216-0856`
- sing-box source rule-set version: `2`

## Files

- `ipsum-level-1.txt` ... `ipsum-level-8.txt`
- `maltrail-malware-domains.txt`
- `maltrail-malware-domains-full.txt` (exact de-duplicated IOC inventory)
- `manifest.json`

## Compatibility aliases

- `maltrail_ip.txt` -> `ipsum-level-1.txt`
- `maltrail_domain.txt` -> exact de-duplicated `maltrail-malware-domains-full.txt` (legacy text compatibility)
