# Generated security rule sets

## IPsum

Levels 1-8 are generated from one pinned `ipsum.txt` snapshot. Duplicate IPs are removed first, then each level is exactly collapsed into CIDRs. The build verifies that the collapsed address set is identical to the source address set, so no unrelated IP can be introduced.

| Level | Unique IPs | Published IP/CIDR entries | Entry reduction |
|---:|---:|---:|---:|
| 1 | 154,717 | 105,401 | 31.87% |
| 2 | 40,044 | 28,945 | 27.72% |
| 3 | 17,816 | 12,747 | 28.45% |
| 4 | 8,070 | 6,460 | 19.95% |
| 5 | 3,175 | 2,971 | 6.43% |
| 6 | 1,086 | 1,065 | 1.93% |
| 7 | 268 | 264 | 1.49% |
| 8 | 42 | 40 | 4.76% |

## Maltrail malware domains

The source is the official `maltrail-malware-domains.txt` derived from Maltrail Trails `malware/` content.

- Raw rows: 1,196,715
- Unique domains after exact de-duplication: 1,196,715
- Exact duplicate rows removed: 0
- Redundant child suffixes removed: 180,223
- Published `domain_suffix` entries: 1,016,492

Suffix compaction is label-aware: a child such as `a.example.com` is removed only when `example.com` itself exists in the source list. A string such as `badexample.com` is not considered a child of `example.com`.

## Source snapshots

- IPsum commit: `36f743b2614f52b2d7ac561c71283d45ddcc20e9`
- Maltrail Trails release: `content-20261212-1008`
- sing-box source rule-set version: `2`

## Files

- `ipsum-level-1.txt` ... `ipsum-level-8.txt`
- `maltrail-malware-domains.txt`
- `maltrail-malware-domains-full.txt` (exact de-duplicated IOC inventory)
- `manifest.json`

## Compatibility aliases

- `maltrail_ip.txt` -> `ipsum-level-1.txt`
- `maltrail_domain.txt` -> exact de-duplicated `maltrail-malware-domains-full.txt` (legacy text compatibility)
