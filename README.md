# Generated security rule sets

## IPsum

Levels 1-8 are generated from one pinned `ipsum.txt` snapshot. Duplicate IPs are removed first, then each level is exactly collapsed into CIDRs. The build verifies that the collapsed address set is identical to the source address set, so no unrelated IP can be introduced.

| Level | Unique IPs | Published IP/CIDR entries | Entry reduction |
|---:|---:|---:|---:|
| 1 | 154,125 | 106,471 | 30.92% |
| 2 | 42,916 | 32,251 | 24.85% |
| 3 | 19,477 | 15,349 | 21.19% |
| 4 | 8,687 | 7,094 | 18.34% |
| 5 | 3,470 | 3,037 | 12.48% |
| 6 | 1,177 | 1,052 | 10.62% |
| 7 | 328 | 304 | 7.32% |
| 8 | 65 | 61 | 6.15% |

## Maltrail malware domains

The source is the official `maltrail-malware-domains.txt` derived from Maltrail Trails `malware/` content.

- Raw rows: 1,227,133
- Unique domains after exact de-duplication: 1,227,133
- Exact duplicate rows removed: 0
- Redundant child suffixes removed: 190,846
- Published `domain_suffix` entries: 1,036,287

Suffix compaction is label-aware: a child such as `a.example.com` is removed only when `example.com` itself exists in the source list. A string such as `badexample.com` is not considered a child of `example.com`.

## Source snapshots

- IPsum commit: `185592a94a33a6a0ac57faaa6425b85ac055d98f`
- Maltrail Trails release: `content-20261220-2225`
- sing-box source rule-set version: `2`

## Files

- `ipsum-level-1.txt` ... `ipsum-level-8.txt`
- `maltrail-malware-domains.txt`
- `maltrail-malware-domains-full.txt` (exact de-duplicated IOC inventory)
- `manifest.json`

## Compatibility aliases

- `maltrail_ip.txt` -> `ipsum-level-1.txt`
- `maltrail_domain.txt` -> exact de-duplicated `maltrail-malware-domains-full.txt` (legacy text compatibility)
