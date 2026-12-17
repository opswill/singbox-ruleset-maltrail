# Generated security rule sets

## IPsum

Levels 1-8 are generated from one pinned `ipsum.txt` snapshot. Duplicate IPs are removed first, then each level is exactly collapsed into CIDRs. The build verifies that the collapsed address set is identical to the source address set, so no unrelated IP can be introduced.

| Level | Unique IPs | Published IP/CIDR entries | Entry reduction |
|---:|---:|---:|---:|
| 1 | 150,467 | 103,077 | 31.50% |
| 2 | 42,105 | 31,322 | 25.61% |
| 3 | 19,526 | 14,691 | 24.76% |
| 4 | 9,549 | 7,423 | 22.26% |
| 5 | 4,041 | 3,440 | 14.87% |
| 6 | 1,461 | 1,334 | 8.69% |
| 7 | 395 | 369 | 6.58% |
| 8 | 78 | 74 | 5.13% |

## Maltrail malware domains

The source is the official `maltrail-malware-domains.txt` derived from Maltrail Trails `malware/` content.

- Raw rows: 1,204,971
- Unique domains after exact de-duplication: 1,204,971
- Exact duplicate rows removed: 0
- Redundant child suffixes removed: 180,936
- Published `domain_suffix` entries: 1,024,035

Suffix compaction is label-aware: a child such as `a.example.com` is removed only when `example.com` itself exists in the source list. A string such as `badexample.com` is not considered a child of `example.com`.

## Source snapshots

- IPsum commit: `200fa1557965a53aa52a5a062cb5e0a9a6bd73d9`
- Maltrail Trails release: `content-20261216-2145`
- sing-box source rule-set version: `2`

## Files

- `ipsum-level-1.txt` ... `ipsum-level-8.txt`
- `maltrail-malware-domains.txt`
- `maltrail-malware-domains-full.txt` (exact de-duplicated IOC inventory)
- `manifest.json`

## Compatibility aliases

- `maltrail_ip.txt` -> `ipsum-level-1.txt`
- `maltrail_domain.txt` -> exact de-duplicated `maltrail-malware-domains-full.txt` (legacy text compatibility)
