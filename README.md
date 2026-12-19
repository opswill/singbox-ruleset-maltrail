# Generated security rule sets

## IPsum

Levels 1-8 are generated from one pinned `ipsum.txt` snapshot. Duplicate IPs are removed first, then each level is exactly collapsed into CIDRs. The build verifies that the collapsed address set is identical to the source address set, so no unrelated IP can be introduced.

| Level | Unique IPs | Published IP/CIDR entries | Entry reduction |
|---:|---:|---:|---:|
| 1 | 153,065 | 105,749 | 30.91% |
| 2 | 43,478 | 32,472 | 25.31% |
| 3 | 20,268 | 15,317 | 24.43% |
| 4 | 9,821 | 7,635 | 22.26% |
| 5 | 4,232 | 3,666 | 13.37% |
| 6 | 1,511 | 1,389 | 8.07% |
| 7 | 411 | 397 | 3.41% |
| 8 | 81 | 79 | 2.47% |

## Maltrail malware domains

The source is the official `maltrail-malware-domains.txt` derived from Maltrail Trails `malware/` content.

- Raw rows: 1,205,495
- Unique domains after exact de-duplication: 1,205,495
- Exact duplicate rows removed: 0
- Redundant child suffixes removed: 181,035
- Published `domain_suffix` entries: 1,024,460

Suffix compaction is label-aware: a child such as `a.example.com` is removed only when `example.com` itself exists in the source list. A string such as `badexample.com` is not considered a child of `example.com`.

## Source snapshots

- IPsum commit: `4db324cd441db1fdad06829ba104302896781a95`
- Maltrail Trails release: `content-20261218-2249`
- sing-box source rule-set version: `2`

## Files

- `ipsum-level-1.txt` ... `ipsum-level-8.txt`
- `maltrail-malware-domains.txt`
- `maltrail-malware-domains-full.txt` (exact de-duplicated IOC inventory)
- `manifest.json`

## Compatibility aliases

- `maltrail_ip.txt` -> `ipsum-level-1.txt`
- `maltrail_domain.txt` -> exact de-duplicated `maltrail-malware-domains-full.txt` (legacy text compatibility)
