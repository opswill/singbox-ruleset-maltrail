# Generated security rule sets

## IPsum

Levels 1-8 are generated from one pinned `ipsum.txt` snapshot. Duplicate IPs are removed first, then each level is exactly collapsed into CIDRs. The build verifies that the collapsed address set is identical to the source address set, so no unrelated IP can be introduced.

| Level | Unique IPs | Published IP/CIDR entries | Entry reduction |
|---:|---:|---:|---:|
| 1 | 154,957 | 105,774 | 31.74% |
| 2 | 39,828 | 29,045 | 27.07% |
| 3 | 17,262 | 12,529 | 27.42% |
| 4 | 7,957 | 6,212 | 21.93% |
| 5 | 3,308 | 2,947 | 10.91% |
| 6 | 1,239 | 1,178 | 4.92% |
| 7 | 321 | 317 | 1.25% |
| 8 | 54 | 52 | 3.70% |

## Maltrail malware domains

The source is the official `maltrail-malware-domains.txt` derived from Maltrail Trails `malware/` content.

- Raw rows: 1,197,254
- Unique domains after exact de-duplication: 1,197,254
- Exact duplicate rows removed: 0
- Redundant child suffixes removed: 180,354
- Published `domain_suffix` entries: 1,016,900

Suffix compaction is label-aware: a child such as `a.example.com` is removed only when `example.com` itself exists in the source list. A string such as `badexample.com` is not considered a child of `example.com`.

## Source snapshots

- IPsum commit: `53901f60d9b082b9abde0285aea3ed41c86c37af`
- Maltrail Trails release: `content-20261213-0514`
- sing-box source rule-set version: `2`

## Files

- `ipsum-level-1.txt` ... `ipsum-level-8.txt`
- `maltrail-malware-domains.txt`
- `maltrail-malware-domains-full.txt` (exact de-duplicated IOC inventory)
- `manifest.json`

## Compatibility aliases

- `maltrail_ip.txt` -> `ipsum-level-1.txt`
- `maltrail_domain.txt` -> exact de-duplicated `maltrail-malware-domains-full.txt` (legacy text compatibility)
