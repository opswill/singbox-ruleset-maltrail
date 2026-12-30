# Generated security rule sets

## IPsum

Levels 1-8 are generated from one pinned `ipsum.txt` snapshot. Duplicate IPs are removed first, then each level is exactly collapsed into CIDRs. The build verifies that the collapsed address set is identical to the source address set, so no unrelated IP can be introduced.

| Level | Unique IPs | Published IP/CIDR entries | Entry reduction |
|---:|---:|---:|---:|
| 1 | 155,676 | 110,215 | 29.20% |
| 2 | 43,095 | 31,464 | 26.99% |
| 3 | 20,737 | 15,209 | 26.66% |
| 4 | 9,754 | 7,639 | 21.68% |
| 5 | 3,645 | 2,891 | 20.69% |
| 6 | 1,322 | 1,052 | 20.42% |
| 7 | 407 | 355 | 12.78% |
| 8 | 75 | 71 | 5.33% |

## Maltrail malware domains

The source is the official `maltrail-malware-domains.txt` derived from Maltrail Trails `malware/` content.

- Raw rows: 1,100,675
- Unique domains after exact de-duplication: 1,100,675
- Exact duplicate rows removed: 0
- Redundant child suffixes removed: 166,060
- Published `domain_suffix` entries: 934,615

Suffix compaction is label-aware: a child such as `a.example.com` is removed only when `example.com` itself exists in the source list. A string such as `badexample.com` is not considered a child of `example.com`.

## Source snapshots

- IPsum commit: `83fe9d906ff913b566bff8e16b6d1bf58229745c`
- Maltrail Trails release: `content-20261229-2250`
- sing-box source rule-set version: `2`

## Files

- `ipsum-level-1.txt` ... `ipsum-level-8.txt`
- `maltrail-malware-domains.txt`
- `maltrail-malware-domains-full.txt` (exact de-duplicated IOC inventory)
- `manifest.json`

## Compatibility aliases

- `maltrail_ip.txt` -> `ipsum-level-1.txt`
- `maltrail_domain.txt` -> exact de-duplicated `maltrail-malware-domains-full.txt` (legacy text compatibility)
