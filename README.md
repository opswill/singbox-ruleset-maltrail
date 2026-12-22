# Generated security rule sets

## IPsum

Levels 1-8 are generated from one pinned `ipsum.txt` snapshot. Duplicate IPs are removed first, then each level is exactly collapsed into CIDRs. The build verifies that the collapsed address set is identical to the source address set, so no unrelated IP can be introduced.

| Level | Unique IPs | Published IP/CIDR entries | Entry reduction |
|---:|---:|---:|---:|
| 1 | 157,130 | 110,367 | 29.76% |
| 2 | 45,573 | 34,510 | 24.28% |
| 3 | 19,767 | 15,254 | 22.83% |
| 4 | 9,112 | 7,224 | 20.72% |
| 5 | 3,935 | 3,318 | 15.68% |
| 6 | 1,506 | 1,326 | 11.95% |
| 7 | 476 | 445 | 6.51% |
| 8 | 112 | 108 | 3.57% |

## Maltrail malware domains

The source is the official `maltrail-malware-domains.txt` derived from Maltrail Trails `malware/` content.

- Raw rows: 1,230,217
- Unique domains after exact de-duplication: 1,230,217
- Exact duplicate rows removed: 0
- Redundant child suffixes removed: 192,141
- Published `domain_suffix` entries: 1,038,076

Suffix compaction is label-aware: a child such as `a.example.com` is removed only when `example.com` itself exists in the source list. A string such as `badexample.com` is not considered a child of `example.com`.

## Source snapshots

- IPsum commit: `489a767fc05e53c2d4f5e56411d82a89ee197020`
- Maltrail Trails release: `content-20261222-0126`
- sing-box source rule-set version: `2`

## Files

- `ipsum-level-1.txt` ... `ipsum-level-8.txt`
- `maltrail-malware-domains.txt`
- `maltrail-malware-domains-full.txt` (exact de-duplicated IOC inventory)
- `manifest.json`

## Compatibility aliases

- `maltrail_ip.txt` -> `ipsum-level-1.txt`
- `maltrail_domain.txt` -> exact de-duplicated `maltrail-malware-domains-full.txt` (legacy text compatibility)
