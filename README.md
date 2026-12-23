# Generated security rule sets

## IPsum

Levels 1-8 are generated from one pinned `ipsum.txt` snapshot. Duplicate IPs are removed first, then each level is exactly collapsed into CIDRs. The build verifies that the collapsed address set is identical to the source address set, so no unrelated IP can be introduced.

| Level | Unique IPs | Published IP/CIDR entries | Entry reduction |
|---:|---:|---:|---:|
| 1 | 156,132 | 109,493 | 29.87% |
| 2 | 45,137 | 33,733 | 25.27% |
| 3 | 20,484 | 15,464 | 24.51% |
| 4 | 9,816 | 7,732 | 21.23% |
| 5 | 3,866 | 3,187 | 17.56% |
| 6 | 1,269 | 1,085 | 14.50% |
| 7 | 402 | 365 | 9.20% |
| 8 | 82 | 77 | 6.10% |

## Maltrail malware domains

The source is the official `maltrail-malware-domains.txt` derived from Maltrail Trails `malware/` content.

- Raw rows: 1,232,444
- Unique domains after exact de-duplication: 1,232,444
- Exact duplicate rows removed: 0
- Redundant child suffixes removed: 192,869
- Published `domain_suffix` entries: 1,039,575

Suffix compaction is label-aware: a child such as `a.example.com` is removed only when `example.com` itself exists in the source list. A string such as `badexample.com` is not considered a child of `example.com`.

## Source snapshots

- IPsum commit: `74561b62d292dfa57a2a420234d2bd17dd2d2931`
- Maltrail Trails release: `content-20261222-2350`
- sing-box source rule-set version: `2`

## Files

- `ipsum-level-1.txt` ... `ipsum-level-8.txt`
- `maltrail-malware-domains.txt`
- `maltrail-malware-domains-full.txt` (exact de-duplicated IOC inventory)
- `manifest.json`

## Compatibility aliases

- `maltrail_ip.txt` -> `ipsum-level-1.txt`
- `maltrail_domain.txt` -> exact de-duplicated `maltrail-malware-domains-full.txt` (legacy text compatibility)
