# Generated security rule sets

## IPsum

Levels 1-8 are generated from one pinned `ipsum.txt` snapshot. Duplicate IPs are removed first, then each level is exactly collapsed into CIDRs. The build verifies that the collapsed address set is identical to the source address set, so no unrelated IP can be introduced.

| Level | Unique IPs | Published IP/CIDR entries | Entry reduction |
|---:|---:|---:|---:|
| 1 | 151,422 | 103,156 | 31.88% |
| 2 | 39,187 | 28,906 | 26.24% |
| 3 | 17,251 | 12,835 | 25.60% |
| 4 | 7,560 | 6,267 | 17.10% |
| 5 | 2,947 | 2,688 | 8.79% |
| 6 | 1,095 | 1,059 | 3.29% |
| 7 | 385 | 381 | 1.04% |
| 8 | 107 | 105 | 1.87% |

## Maltrail malware domains

The source is the official `maltrail-malware-domains.txt` derived from Maltrail Trails `malware/` content.

- Raw rows: 1,191,305
- Unique domains after exact de-duplication: 1,191,305
- Exact duplicate rows removed: 0
- Redundant child suffixes removed: 178,268
- Published `domain_suffix` entries: 1,013,037

Suffix compaction is label-aware: a child such as `a.example.com` is removed only when `example.com` itself exists in the source list. A string such as `badexample.com` is not considered a child of `example.com`.

## Source snapshots

- IPsum commit: `f39f5aa5327e7b757b6654f02770f3fa2a010f54`
- Maltrail Trails release: `content-20261208-0259`
- sing-box source rule-set version: `2`

## Files

- `ipsum-level-1.txt` ... `ipsum-level-8.txt`
- `maltrail-malware-domains.txt`
- `maltrail-malware-domains-full.txt` (exact de-duplicated IOC inventory)
- `manifest.json`

## Compatibility aliases

- `maltrail_ip.txt` -> `ipsum-level-1.txt`
- `maltrail_domain.txt` -> exact de-duplicated `maltrail-malware-domains-full.txt` (legacy text compatibility)
