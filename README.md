# Generated security rule sets

## IPsum

Levels 1-8 are generated from one pinned `ipsum.txt` snapshot. Duplicate IPs are removed first, then each level is exactly collapsed into CIDRs. The build verifies that the collapsed address set is identical to the source address set, so no unrelated IP can be introduced.

| Level | Unique IPs | Published IP/CIDR entries | Entry reduction |
|---:|---:|---:|---:|
| 1 | 179,755 | 129,459 | 27.98% |
| 2 | 38,376 | 28,080 | 26.83% |
| 3 | 17,104 | 12,470 | 27.09% |
| 4 | 7,898 | 6,088 | 22.92% |
| 5 | 2,682 | 2,344 | 12.60% |
| 6 | 702 | 657 | 6.41% |
| 7 | 143 | 134 | 6.29% |
| 8 | 37 | 35 | 5.41% |

## Maltrail malware domains

The source is the official `maltrail-malware-domains.txt` derived from Maltrail Trails `malware/` content.

- Raw rows: 1,171,724
- Unique domains after exact de-duplication: 1,171,724
- Exact duplicate rows removed: 0
- Redundant child suffixes removed: 174,134
- Published `domain_suffix` entries: 997,590

Suffix compaction is label-aware: a child such as `a.example.com` is removed only when `example.com` itself exists in the source list. A string such as `badexample.com` is not considered a child of `example.com`.

## Source snapshots

- IPsum commit: `14b3a26941fdda5486978aaf12b1440646094955`
- Maltrail Trails release: `content-20261129-2118`
- sing-box source rule-set version: `2`

## Files

- `ipsum-level-1.txt` ... `ipsum-level-8.txt`
- `maltrail-malware-domains.txt`
- `maltrail-malware-domains-full.txt` (exact de-duplicated IOC inventory)
- `manifest.json`

## Compatibility aliases

- `maltrail_ip.txt` -> `ipsum-level-1.txt`
- `maltrail_domain.txt` -> exact de-duplicated `maltrail-malware-domains-full.txt` (legacy text compatibility)
