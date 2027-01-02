# Generated security rule sets

## IPsum

Levels 1-8 are generated from one pinned `ipsum.txt` snapshot. Duplicate IPs are removed first, then each level is exactly collapsed into CIDRs. The build verifies that the collapsed address set is identical to the source address set, so no unrelated IP can be introduced.

| Level | Unique IPs | Published IP/CIDR entries | Entry reduction |
|---:|---:|---:|---:|
| 1 | 173,164 | 120,902 | 30.18% |
| 2 | 44,863 | 32,993 | 26.46% |
| 3 | 22,210 | 15,842 | 28.67% |
| 4 | 10,899 | 7,958 | 26.98% |
| 5 | 4,749 | 3,709 | 21.90% |
| 6 | 1,731 | 1,439 | 16.87% |
| 7 | 519 | 466 | 10.21% |
| 8 | 100 | 90 | 10.00% |

## Maltrail malware domains

The source is the official `maltrail-malware-domains.txt` derived from Maltrail Trails `malware/` content.

- Raw rows: 665,830
- Unique domains after exact de-duplication: 665,830
- Exact duplicate rows removed: 0
- Redundant child suffixes removed: 134,618
- Published `domain_suffix` entries: 531,212

Suffix compaction is label-aware: a child such as `a.example.com` is removed only when `example.com` itself exists in the source list. A string such as `badexample.com` is not considered a child of `example.com`.

## Source snapshots

- IPsum commit: `3bcf86a91536fa4dab5c1dbd335f848f1687627b`
- Maltrail Trails release: `content-20270101-2052`
- sing-box source rule-set version: `2`

## Files

- `ipsum-level-1.txt` ... `ipsum-level-8.txt`
- `maltrail-malware-domains.txt`
- `maltrail-malware-domains-full.txt` (exact de-duplicated IOC inventory)
- `manifest.json`

## Compatibility aliases

- `maltrail_ip.txt` -> `ipsum-level-1.txt`
- `maltrail_domain.txt` -> exact de-duplicated `maltrail-malware-domains-full.txt` (legacy text compatibility)
