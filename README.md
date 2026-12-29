# Generated security rule sets

## IPsum

Levels 1-8 are generated from one pinned `ipsum.txt` snapshot. Duplicate IPs are removed first, then each level is exactly collapsed into CIDRs. The build verifies that the collapsed address set is identical to the source address set, so no unrelated IP can be introduced.

| Level | Unique IPs | Published IP/CIDR entries | Entry reduction |
|---:|---:|---:|---:|
| 1 | 151,802 | 106,047 | 30.14% |
| 2 | 43,425 | 32,215 | 25.81% |
| 3 | 20,791 | 15,616 | 24.89% |
| 4 | 9,647 | 7,585 | 21.37% |
| 5 | 3,945 | 3,044 | 22.84% |
| 6 | 1,551 | 1,221 | 21.28% |
| 7 | 543 | 467 | 14.00% |
| 8 | 135 | 121 | 10.37% |

## Maltrail malware domains

The source is the official `maltrail-malware-domains.txt` derived from Maltrail Trails `malware/` content.

- Raw rows: 1,255,939
- Unique domains after exact de-duplication: 1,255,939
- Exact duplicate rows removed: 0
- Redundant child suffixes removed: 201,628
- Published `domain_suffix` entries: 1,054,311

Suffix compaction is label-aware: a child such as `a.example.com` is removed only when `example.com` itself exists in the source list. A string such as `badexample.com` is not considered a child of `example.com`.

## Source snapshots

- IPsum commit: `77926fdaf45a376ee7c5a089f9bb16fc341dc669`
- Maltrail Trails release: `content-20261228-2326`
- sing-box source rule-set version: `2`

## Files

- `ipsum-level-1.txt` ... `ipsum-level-8.txt`
- `maltrail-malware-domains.txt`
- `maltrail-malware-domains-full.txt` (exact de-duplicated IOC inventory)
- `manifest.json`

## Compatibility aliases

- `maltrail_ip.txt` -> `ipsum-level-1.txt`
- `maltrail_domain.txt` -> exact de-duplicated `maltrail-malware-domains-full.txt` (legacy text compatibility)
