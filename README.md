# Generated security rule sets

## IPsum

Levels 1-8 are generated from one pinned `ipsum.txt` snapshot. Duplicate IPs are removed first, then each level is exactly collapsed into CIDRs. The build verifies that the collapsed address set is identical to the source address set, so no unrelated IP can be introduced.

| Level | Unique IPs | Published IP/CIDR entries | Entry reduction |
|---:|---:|---:|---:|
| 1 | 150,874 | 104,449 | 30.77% |
| 2 | 44,202 | 32,800 | 25.80% |
| 3 | 21,163 | 16,160 | 23.64% |
| 4 | 10,213 | 7,969 | 21.97% |
| 5 | 4,290 | 3,724 | 13.19% |
| 6 | 1,456 | 1,332 | 8.52% |
| 7 | 417 | 394 | 5.52% |
| 8 | 91 | 88 | 3.30% |

## Maltrail malware domains

The source is the official `maltrail-malware-domains.txt` derived from Maltrail Trails `malware/` content.

- Raw rows: 1,221,804
- Unique domains after exact de-duplication: 1,221,804
- Exact duplicate rows removed: 0
- Redundant child suffixes removed: 190,758
- Published `domain_suffix` entries: 1,031,046

Suffix compaction is label-aware: a child such as `a.example.com` is removed only when `example.com` itself exists in the source list. A string such as `badexample.com` is not considered a child of `example.com`.

## Source snapshots

- IPsum commit: `0647ec7caf3e202944f424d9fad155c8c29a33b2`
- Maltrail Trails release: `content-20261219-2210`
- sing-box source rule-set version: `2`

## Files

- `ipsum-level-1.txt` ... `ipsum-level-8.txt`
- `maltrail-malware-domains.txt`
- `maltrail-malware-domains-full.txt` (exact de-duplicated IOC inventory)
- `manifest.json`

## Compatibility aliases

- `maltrail_ip.txt` -> `ipsum-level-1.txt`
- `maltrail_domain.txt` -> exact de-duplicated `maltrail-malware-domains-full.txt` (legacy text compatibility)
