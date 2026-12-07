# Generated security rule sets

## IPsum

Levels 1-8 are generated from one pinned `ipsum.txt` snapshot. Duplicate IPs are removed first, then each level is exactly collapsed into CIDRs. The build verifies that the collapsed address set is identical to the source address set, so no unrelated IP can be introduced.

| Level | Unique IPs | Published IP/CIDR entries | Entry reduction |
|---:|---:|---:|---:|
| 1 | 142,769 | 98,656 | 30.90% |
| 2 | 38,125 | 27,755 | 27.20% |
| 3 | 16,675 | 12,486 | 25.12% |
| 4 | 7,030 | 5,757 | 18.11% |
| 5 | 2,525 | 2,278 | 9.78% |
| 6 | 724 | 690 | 4.70% |
| 7 | 143 | 139 | 2.80% |
| 8 | 29 | 26 | 10.34% |

## Maltrail malware domains

The source is the official `maltrail-malware-domains.txt` derived from Maltrail Trails `malware/` content.

- Raw rows: 1,190,687
- Unique domains after exact de-duplication: 1,190,687
- Exact duplicate rows removed: 0
- Redundant child suffixes removed: 178,226
- Published `domain_suffix` entries: 1,012,461

Suffix compaction is label-aware: a child such as `a.example.com` is removed only when `example.com` itself exists in the source list. A string such as `badexample.com` is not considered a child of `example.com`.

## Source snapshots

- IPsum commit: `6cd9c913c5f4ebbc00eca7133175b9351a4883ad`
- Maltrail Trails release: `content-20261206-2117`
- sing-box source rule-set version: `2`

## Files

- `ipsum-level-1.txt` ... `ipsum-level-8.txt`
- `maltrail-malware-domains.txt`
- `maltrail-malware-domains-full.txt` (exact de-duplicated IOC inventory)
- `manifest.json`

## Compatibility aliases

- `maltrail_ip.txt` -> `ipsum-level-1.txt`
- `maltrail_domain.txt` -> exact de-duplicated `maltrail-malware-domains-full.txt` (legacy text compatibility)
