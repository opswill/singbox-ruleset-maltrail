# Generated security rule sets

## IPsum

Levels 1-8 are generated from one pinned `ipsum.txt` snapshot. Duplicate IPs are removed first, then each level is exactly collapsed into CIDRs. The build verifies that the collapsed address set is identical to the source address set, so no unrelated IP can be introduced.

| Level | Unique IPs | Published IP/CIDR entries | Entry reduction |
|---:|---:|---:|---:|
| 1 | 153,887 | 103,706 | 32.61% |
| 2 | 39,477 | 28,323 | 28.25% |
| 3 | 17,390 | 12,705 | 26.94% |
| 4 | 7,375 | 5,900 | 20.00% |
| 5 | 2,908 | 2,623 | 9.80% |
| 6 | 943 | 915 | 2.97% |
| 7 | 157 | 154 | 1.91% |
| 8 | 11 | 9 | 18.18% |

## Maltrail malware domains

The source is the official `maltrail-malware-domains.txt` derived from Maltrail Trails `malware/` content.

- Raw rows: 1,195,785
- Unique domains after exact de-duplication: 1,195,785
- Exact duplicate rows removed: 0
- Redundant child suffixes removed: 179,973
- Published `domain_suffix` entries: 1,015,812

Suffix compaction is label-aware: a child such as `a.example.com` is removed only when `example.com` itself exists in the source list. A string such as `badexample.com` is not considered a child of `example.com`.

## Source snapshots

- IPsum commit: `3002f1dd37f066d0eee378b6c24bed106561f712`
- Maltrail Trails release: `content-20261211-0012`
- sing-box source rule-set version: `2`

## Files

- `ipsum-level-1.txt` ... `ipsum-level-8.txt`
- `maltrail-malware-domains.txt`
- `maltrail-malware-domains-full.txt` (exact de-duplicated IOC inventory)
- `manifest.json`

## Compatibility aliases

- `maltrail_ip.txt` -> `ipsum-level-1.txt`
- `maltrail_domain.txt` -> exact de-duplicated `maltrail-malware-domains-full.txt` (legacy text compatibility)
