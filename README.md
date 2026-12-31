# Generated security rule sets

## IPsum

Levels 1-8 are generated from one pinned `ipsum.txt` snapshot. Duplicate IPs are removed first, then each level is exactly collapsed into CIDRs. The build verifies that the collapsed address set is identical to the source address set, so no unrelated IP can be introduced.

| Level | Unique IPs | Published IP/CIDR entries | Entry reduction |
|---:|---:|---:|---:|
| 1 | 155,054 | 109,693 | 29.25% |
| 2 | 43,988 | 32,413 | 26.31% |
| 3 | 21,241 | 15,430 | 27.36% |
| 4 | 10,252 | 7,687 | 25.02% |
| 5 | 4,107 | 3,193 | 22.25% |
| 6 | 1,443 | 1,183 | 18.02% |
| 7 | 436 | 388 | 11.01% |
| 8 | 65 | 60 | 7.69% |

## Maltrail malware domains

The source is the official `maltrail-malware-domains.txt` derived from Maltrail Trails `malware/` content.

- Raw rows: 665,918
- Unique domains after exact de-duplication: 665,918
- Exact duplicate rows removed: 0
- Redundant child suffixes removed: 134,950
- Published `domain_suffix` entries: 530,968

Suffix compaction is label-aware: a child such as `a.example.com` is removed only when `example.com` itself exists in the source list. A string such as `badexample.com` is not considered a child of `example.com`.

## Source snapshots

- IPsum commit: `c3a81e37458be1fc3b7028ee8c68a578257d8e94`
- Maltrail Trails release: `content-20261231-0055`
- sing-box source rule-set version: `2`

## Files

- `ipsum-level-1.txt` ... `ipsum-level-8.txt`
- `maltrail-malware-domains.txt`
- `maltrail-malware-domains-full.txt` (exact de-duplicated IOC inventory)
- `manifest.json`

## Compatibility aliases

- `maltrail_ip.txt` -> `ipsum-level-1.txt`
- `maltrail_domain.txt` -> exact de-duplicated `maltrail-malware-domains-full.txt` (legacy text compatibility)
