# Generated security rule sets

## IPsum

Levels 1-8 are generated from one pinned `ipsum.txt` snapshot. Duplicate IPs are removed first, then each level is exactly collapsed into CIDRs. The build verifies that the collapsed address set is identical to the source address set, so no unrelated IP can be introduced.

| Level | Unique IPs | Published IP/CIDR entries | Entry reduction |
|---:|---:|---:|---:|
| 1 | 144,993 | 100,013 | 31.02% |
| 2 | 38,796 | 27,989 | 27.86% |
| 3 | 17,418 | 12,902 | 25.93% |
| 4 | 7,819 | 6,127 | 21.64% |
| 5 | 2,495 | 2,154 | 13.67% |
| 6 | 578 | 534 | 7.61% |
| 7 | 117 | 115 | 1.71% |
| 8 | 21 | 20 | 4.76% |

## Maltrail malware domains

The source is the official `maltrail-malware-domains.txt` derived from Maltrail Trails `malware/` content.

- Raw rows: 1,156,707
- Unique domains after exact de-duplication: 1,156,707
- Exact duplicate rows removed: 0
- Redundant child suffixes removed: 173,228
- Published `domain_suffix` entries: 983,479

Suffix compaction is label-aware: a child such as `a.example.com` is removed only when `example.com` itself exists in the source list. A string such as `badexample.com` is not considered a child of `example.com`.

## Source snapshots

- IPsum commit: `42f55647950e0ec248eec45a196ffecb10f279f3`
- Maltrail Trails release: `content-20261128-2055`
- sing-box source rule-set version: `2`

## Files

- `ipsum-level-1.txt` ... `ipsum-level-8.txt`
- `maltrail-malware-domains.txt`
- `maltrail-malware-domains-full.txt` (exact de-duplicated IOC inventory)
- `manifest.json`

## Compatibility aliases

- `maltrail_ip.txt` -> `ipsum-level-1.txt`
- `maltrail_domain.txt` -> exact de-duplicated `maltrail-malware-domains-full.txt` (legacy text compatibility)
