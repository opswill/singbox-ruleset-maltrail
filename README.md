# Generated security rule sets

## IPsum

Levels 1-8 are generated from one pinned `ipsum.txt` snapshot. Duplicate IPs are removed first, then each level is exactly collapsed into CIDRs. The build verifies that the collapsed address set is identical to the source address set, so no unrelated IP can be introduced.

| Level | Unique IPs | Published IP/CIDR entries | Entry reduction |
|---:|---:|---:|---:|
| 1 | 173,111 | 120,736 | 30.26% |
| 2 | 44,134 | 32,475 | 26.42% |
| 3 | 21,533 | 15,347 | 28.73% |
| 4 | 10,525 | 7,539 | 28.37% |
| 5 | 4,392 | 3,338 | 24.00% |
| 6 | 1,626 | 1,298 | 20.17% |
| 7 | 477 | 421 | 11.74% |
| 8 | 99 | 90 | 9.09% |

## Maltrail malware domains

The source is the official `maltrail-malware-domains.txt` derived from Maltrail Trails `malware/` content.

- Raw rows: 665,781
- Unique domains after exact de-duplication: 665,781
- Exact duplicate rows removed: 0
- Redundant child suffixes removed: 134,611
- Published `domain_suffix` entries: 531,170

Suffix compaction is label-aware: a child such as `a.example.com` is removed only when `example.com` itself exists in the source list. A string such as `badexample.com` is not considered a child of `example.com`.

## Source snapshots

- IPsum commit: `b359de0a48de926e0d32fb6c6af7c0bd254fc62c`
- Maltrail Trails release: `content-20261231-2033`
- sing-box source rule-set version: `2`

## Files

- `ipsum-level-1.txt` ... `ipsum-level-8.txt`
- `maltrail-malware-domains.txt`
- `maltrail-malware-domains-full.txt` (exact de-duplicated IOC inventory)
- `manifest.json`

## Compatibility aliases

- `maltrail_ip.txt` -> `ipsum-level-1.txt`
- `maltrail_domain.txt` -> exact de-duplicated `maltrail-malware-domains-full.txt` (legacy text compatibility)
