# AlphaCTI threat intelligence

Indicators, detection rules and hunt queries from AlphaCTI research. Each folder covers one threat and links to the full report on [alphacti.us](https://alphacti.us).

All content is **TLP:CLEAR**. Use it freely, and credit AlphaCTI where you republish it (see [LICENSE.md](LICENSE.md)).

## Contents

| Folder | Threat | Latest update |
| --- | --- | --- |
| [nemesiis-cve-2026-142748](nemesiis-cve-2026-142748/) | NemesIIS, ASP.NET cookieless-segment code injection on IIS (CVE-2026-142748) | 16 December 2026 |

## How to use this repository

- `iocs.csv` in each folder is machine-readable. IP addresses are plain; URLs and domains are defanged (`hxxp`, `[.]`) so they cannot be clicked by accident.
- Detection rules are starting points. Test them against your own telemetry and tune before using them as alerts.
- Source IPs from mass exploitation rotate quickly and often include VPN and Tor exits. Use them to hunt past activity, and block with care.

## Feedback

Found a false positive, a missed variant, or activity we should look at? Open an issue or email info@alphacti.us.
