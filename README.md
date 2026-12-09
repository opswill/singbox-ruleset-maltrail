# Generated security rule sets

## IPsum

Levels 1-8 are generated from one pinned `ipsum.txt` snapshot. Duplicate IPs are removed first, then each level is exactly collapsed into CIDRs. The build verifies that the collapsed address set is identical to the source address set, so no unrelated IP can be introduced.

| Level | Unique IPs | Published IP/CIDR entries | Entry reduction |
|---:|---:|---:|---:|
| 1 | 156,459 | 106,961 | 31.64% |
| 2 | 39,942 | 29,443 | 26.29% |
| 3 | 17,472 | 12,592 | 27.93% |
| 4 | 8,205 | 6,498 | 20.80% |
| 5 | 3,238 | 2,930 | 9.51% |
| 6 | 1,093 | 1,054 | 3.57% |
| 7 | 254 | 249 | 1.97% |
| 8 | 47 | 44 | 6.38% |

## Maltrail malware domains

The source is the official `maltrail-malware-domains.txt` derived from Maltrail Trails `malware/` content.

- Raw rows: 1,193,635
- Unique domains after exact de-duplication: 1,193,635
- Exact duplicate rows removed: 0
- Redundant child suffixes removed: 179,169
- Published `domain_suffix` entries: 1,014,466

Suffix compaction is label-aware: a child such as `a.example.com` is removed only when `example.com` itself exists in the source list. A string such as `badexample.com` is not considered a child of `example.com`.

## Source snapshots

- IPsum commit: `8aa5650c5ffaf00557e1b0b36bcaa0cac0e5304c`
- Maltrail Trails release: `content-20261208-1932`
- sing-box source rule-set version: `2`

## Files

- `ipsum-level-1.txt` ... `ipsum-level-8.txt`
- `maltrail-malware-domains.txt`
- `maltrail-malware-domains-full.txt` (exact de-duplicated IOC inventory)
- `manifest.json`

## Compatibility aliases

- `maltrail_ip.txt` -> `ipsum-level-1.txt`
- `maltrail_domain.txt` -> exact de-duplicated `maltrail-malware-domains-full.txt` (legacy text compatibility)
