# Generated security rule sets

## IPsum

Levels 1-8 are generated from one pinned `ipsum.txt` snapshot. Duplicate IPs are removed first, then each level is exactly collapsed into CIDRs. The build verifies that the collapsed address set is identical to the source address set, so no unrelated IP can be introduced.

| Level | Unique IPs | Published IP/CIDR entries | Entry reduction |
|---:|---:|---:|---:|
| 1 | 183,648 | 131,417 | 28.44% |
| 2 | 39,031 | 28,204 | 27.74% |
| 3 | 17,229 | 12,419 | 27.92% |
| 4 | 7,755 | 5,840 | 24.69% |
| 5 | 2,610 | 2,290 | 12.26% |
| 6 | 666 | 629 | 5.56% |
| 7 | 124 | 119 | 4.03% |
| 8 | 38 | 35 | 7.89% |

## Maltrail malware domains

The source is the official `maltrail-malware-domains.txt` derived from Maltrail Trails `malware/` content.

- Raw rows: 1,188,723
- Unique domains after exact de-duplication: 1,188,723
- Exact duplicate rows removed: 0
- Redundant child suffixes removed: 178,035
- Published `domain_suffix` entries: 1,010,688

Suffix compaction is label-aware: a child such as `a.example.com` is removed only when `example.com` itself exists in the source list. A string such as `badexample.com` is not considered a child of `example.com`.

## Source snapshots

- IPsum commit: `e47c1cf7c0703935247c3a2e0f6372fdf0808abf`
- Maltrail Trails release: `content-20261205-2118`
- sing-box source rule-set version: `2`

## Files

- `ipsum-level-1.txt` ... `ipsum-level-8.txt`
- `maltrail-malware-domains.txt`
- `maltrail-malware-domains-full.txt` (exact de-duplicated IOC inventory)
- `manifest.json`

## Compatibility aliases

- `maltrail_ip.txt` -> `ipsum-level-1.txt`
- `maltrail_domain.txt` -> exact de-duplicated `maltrail-malware-domains-full.txt` (legacy text compatibility)
