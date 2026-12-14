# Generated security rule sets

## IPsum

Levels 1-8 are generated from one pinned `ipsum.txt` snapshot. Duplicate IPs are removed first, then each level is exactly collapsed into CIDRs. The build verifies that the collapsed address set is identical to the source address set, so no unrelated IP can be introduced.

| Level | Unique IPs | Published IP/CIDR entries | Entry reduction |
|---:|---:|---:|---:|
| 1 | 155,037 | 105,864 | 31.72% |
| 2 | 39,970 | 28,831 | 27.87% |
| 3 | 17,601 | 13,131 | 25.40% |
| 4 | 8,189 | 6,634 | 18.99% |
| 5 | 3,595 | 3,171 | 11.79% |
| 6 | 1,428 | 1,328 | 7.00% |
| 7 | 433 | 416 | 3.93% |
| 8 | 83 | 78 | 6.02% |

## Maltrail malware domains

The source is the official `maltrail-malware-domains.txt` derived from Maltrail Trails `malware/` content.

- Raw rows: 1,198,580
- Unique domains after exact de-duplication: 1,198,580
- Exact duplicate rows removed: 0
- Redundant child suffixes removed: 180,633
- Published `domain_suffix` entries: 1,017,947

Suffix compaction is label-aware: a child such as `a.example.com` is removed only when `example.com` itself exists in the source list. A string such as `badexample.com` is not considered a child of `example.com`.

## Source snapshots

- IPsum commit: `353de1bef4b9a7fdc582c4168a46c69373ec0076`
- Maltrail Trails release: `content-20261213-2252`
- sing-box source rule-set version: `2`

## Files

- `ipsum-level-1.txt` ... `ipsum-level-8.txt`
- `maltrail-malware-domains.txt`
- `maltrail-malware-domains-full.txt` (exact de-duplicated IOC inventory)
- `manifest.json`

## Compatibility aliases

- `maltrail_ip.txt` -> `ipsum-level-1.txt`
- `maltrail_domain.txt` -> exact de-duplicated `maltrail-malware-domains-full.txt` (legacy text compatibility)
