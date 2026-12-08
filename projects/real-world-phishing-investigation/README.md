# Real-World Phishing Investigation & Threat Correlation

**Personal cybersecurity portfolio | 7 December 2026 | Defensive email triage**

## 60-second summary

- **Problem:** Determine whether six real emails were phishing or legitimate, and identify patterns between suspicious messages.
- **My work:** Reviewed sender information and authentication results, investigated sending IPs and historical abuse, and compared existing URL scans using Gmail, AbuseIPDB, IPinfo and urlscan.io. Header and HTML extraction and documentation were AI-assisted.
- **Findings:** Two cases were assessed as high-confidence phishing, three as likely phishing and one Apple notification as legitimate with high confidence. The Ledger impersonation passed SPF, DKIM and DMARC, its sending IP had a 0% abuse score despite 11 historical reports, and its destination domain was marked malicious by Google Safe Browsing as displayed on 7 December.
- **Next steps:** Report suspicious messages, verify account alerts independently, and use specific indicators for targeted detection rather than blocking shared infrastructure. No actual compromise or attacker identity was established.

## Overview
I investigated six real emails from my personal mailbox: five suspected phishing messages and one likely legitimate iCloud notification as a control. I performed practical OSINT lookups and reviewed the evidence with AI-assisted header/HTML extraction and documentation. The scope was passive triage: no direct visits to suspicious destinations, credential submission, exploitation, or confirmation of compromise.

## Tools and methodology
1. Gmail: sender details, Spam folder, visual triage, original MIME, Authentication-Results, Received-SPF, From, Return-Path and DKIM-Signature.
2. AbuseIPDB: sending IP reputation, historical report comments, dates, categories, ASN, WHOIS view.
3. IPinfo: ASN, provider, geolocation, network ranges, hostnames, hosting/privacy classification and abuse contact.
4. HTML anchor extraction: inspected href attributes without opening links; omitted recipient-specific tracking values and defanged suspicious indicators.
5. urlscan.io Search Scans: existing public scans, submitted/effective URLs, redirects, network infrastructure, screenshots, historical verdicts and live Google Safe Browsing status.
6. Threat correlation: compared the email themes, sender structures, URL paths, parameter names and external reports.

VirusTotal was discussed but not used. AbuseIPDB obtains some network metadata from IPinfo, so those sources are not fully independent.

## Case register

| Case | Mailbox date | Lure | Assessment |
|---|---|---|---|
| 001 | 2026-12-03 | Cloud storage deadline; payment update | Likely phishing |
| 002 | 2026-11-27 | Black Friday cloud storage discount | Likely phishing |
| 003 | 2026-11-22 | Danish backup suspension warning | Likely phishing |
| 004 | 2026-12-01 | Ledger device update | Phishing, high confidence |
| 005 | 2026-11-30 | iCloud storage almost full | Legitimate, high confidence |
| 006 | 2026-12-06 | Storage 100% Used Free Up Space | Phishing, high confidence |

### Social engineering
001 and 003 used fear of data loss and urgency. 002 offered up to 85% off. 004 impersonated Ledger and requested a security update before 31 December. 006 contained contradictory capacity claims (100% vs 48.9/50 GB), an unfilled plan placeholder, and an instruction to replace sample values before sending. 005 served as a genuine-looking comparison, with specific storage usage, aligned Apple domains and an option to reduce storage usage instead of paying.

## Email authentication
Receiver-reported Gmail results, rechecked from original messages on 7 December. NR means not reported, not an observed DMARC failure.

| Case | From domain | Return-Path domain | SPF | DKIM | DMARC |
|---|---|---|---|---|---|
| 001 | zwpri[.]oyw | sb046.daringtimber.web[.]id | PASS | PASS | NR |
| 002 | jddgb[.]ffu | sb030.cybernextharian.my[.]id | PASS | FAIL | NR |
| 003 | gypsymoons[.]com | 5c53545f.gypsymoons[.]com | PASS | PASS | PASS |
| 004 | agrodielyvyder[.]sk | agrodielyvyder[.]sk | PASS | PASS | PASS |
| 005 | email.apple.com | email.apple.com | PASS | PASS | PASS |
| 006 | ndemd[.]fvd | sb063.bedajembatansinergi.my[.]id | PASS | PASS | NR |

SPF authorizes the sending server for the envelope domain. DKIM verifies a signature for the signing domain. DMARC requires an aligned successful SPF or DKIM result. The authenticated domains in cases 003 and 004 are not the impersonated brands. The DKIM failure in case 002 was observed, but its cause was not established. **Authentication is not trust.**

## Sending IP intelligence

| Case | IP | ASN / provider | Reported location | AbuseIPDB score | Historical reports |
|---|---|---|---|---:|---:|
| 001 | 51.178.172.175 | AS16276 / OVH | Roubaix, France | 0% | 0 |
| 002 | 185.215.184.102 | AS202759 / RJ Network | Tallinn, Estonia | 0% | 0 |
| 003 | 185.250.119.87 | AS204391 / NBI SIA | Riga, Latvia | 0% | 0 |
| 004 | 193.163.77.20 | AS29405 / WebCreators | Bratislava, Slovakia | 0% | 11 |
| 005 | 17.132.110.69 | AS714 / Apple | Santa Clara, USA | 0% | 1 |
| 006 | 5.135.59.174 | AS16276 / OVH | Roubaix, France | 0% | 1 |

- **006:** a historical report dated 14 Nov 2026 19:39 UTC categorizes the same IP as email spam and phishing, with a comment matching the subject "Storage 100% Used Free Up Space." My email arrived on 6 December. This provides strong external corroboration but does not establish a common actor.
- **004:** 11 reports from seven reporters, latest 28 Sep 2026, include historical email spam, phishing, spoofing and other categories. Some SSH-tagged comments list mail ports rather than standard SSH port 22; report labels are not conclusive evidence.
- **005:** one historical Brute-Force-tagged report from 4 Nov 2025 contains a visible SMTP 450 greylisting log, which does not establish a password attack. Apple subnet 17.0.0.0/8 was whitelisted by AbuseIPDB.
- **001/006:** common ASN and reported city, different IP ranges. Conflicting hostname data was not used for attribution.

## URL analysis and indicator register

Suspicious domains/paths are defanged; do not visit them. All recipient-specific URL values are excluded.

| Case | Indicator | Assessment |
|---|---|---|
| 001, 002 | storage.googleapis[.]com/silwasijwat/silwasijawat.html | Shared exact host/path; no matching search results |
| 006 | storage.googleapis[.]com/ohedikechnew/ohedikechnew1.html | Similar URL structure; no matching search results |
| 003 | track.easyborrowmoney[.]com | Observed tracking host; related historical scan |
| 003 | nexho[.]info | Intermediate domain observed in related scan only |
| 004 | ledgernewdeviceupdates[.]com | High-priority malicious domain indicator |
| 001, 002, 006 | Repeated alert-prefixed sender local-part | Correlation signal, individual identifier omitted |
| 005 | Apple domains and AS714 | Legitimate control, not an IOC |

The unauthenticated urlscan search was limited to the last 30 days. A 4 Dec scan for a near-match bucket (one extra letter) returned NoSuchBucket and no classification; it was not the exact URL from my emails. No result or no classification is not a clean verdict.

### Case 003: historical redirect evidence
The 9 Nov related public scan used the same tracking domain but a different path token. The observed sequence was:

```text
track.easyborrowmoney[.]com
  -> HTTP 302 -> nexho[.]info
  -> HTTP 302 -> google.com
  -> HTTP 301 -> www.google.com
```

The first two domains were on Cloudflare AS13335 and displayed as approximately one month old. The scan had 43 requests, 5 domains, 5 IPs and 4 cookies. Redirect parameters included email, cid and suid; values are excluded. The final Google page was observed, but the original email's exact link behavior, cloaking and any credential collection were not established.

### Case 004: comparative public scans
The exact suspicious root domain was found in six public search results. Two scans demonstrate why a single observation is insufficient.

| Metric | 2 Dec 2026 | 5 Dec 2026 |
|---|---|---|
| Scan location | United States | Austria |
| Main IP | 172.67.133.175 | 172.67.133.175 |
| Requests | 9 | 53 |
| Domains | 2 | 4 |
| Cookies | 0 | 1 |
| Page screenshot | Cloudflare security verification | Ledger-branded landing page |
| urlscan verdict | No classification | Potentially Malicious; Ledger targeting |
| Google Safe Browsing live status on 7 Dec | Malicious | Malicious |

The displayed domain age was 7 days; TLS certificate issued 30 Nov 2026 by YE1. Cloudflare AS13335 and Fastly AS54113 were observed in the later scan; the current DNS A record displayed was 104.21.5.177. Font Awesome, jQuery and SweetAlert were detected, but are not intrinsically malicious. A security challenge is not proof of anti-analysis, nor does the CDN IP identify the origin server. No actual theft of wallet recovery phrases was demonstrated.

## Threat correlation and conclusion
Cases 001 and 002 share the exact URL host/path and sender local-part. Case 006 shares the sender pattern, cloud storage lure, similar Return-Path/DKIM structure, and query keys act, pid, uid, vid, ofid, lid, cid. The additional shared ASN for 001 and 006 is weaker context. Together these support a likely related campaign cluster, not attribution to a specific attacker. Cases 003 and 004 are assessed separately; shared hosting or CDN providers alone do not link campaigns.

The most valuable lessons:
- SPF, DKIM, DMARC PASS and valid HTTPS do not guarantee safety.
- A 0% reputation score can coexist with historical abuse.
- Exact URL spelling, report comments and scan dates matter.
- Separate a sending IP from a destination IP, and an edge IP from an origin server.
- Preserve evidence, protect privacy, and separate observations from hypotheses.

## Recommended response
Report suspicious messages through the mail provider; verify subscription or software updates through independently accessed official apps/sites. Do not follow payment, update or unsubscribe links from suspicious messages. Use exact malicious URL/domain indicators for targeted detection, not blanket blocking of shared Google, Cloudflare, OVH or Apple infrastructure. If data were submitted, investigate and contain the affected account through the relevant provider.

## Scope and evidence
Completed within the passive investigation scope. No direct target interaction, endpoint telemetry, exhaustive historical searches, origin-server attribution, or confirmation of actual compromise. The private evidence archive and EN–LT notes are maintained separately. Raw messages, personal details, tracking tokens and third-party account identifiers are not published.

Tools: [Gmail help](https://support.google.com/mail/), [AbuseIPDB](https://www.abuseipdb.com/), [IPinfo](https://ipinfo.io/), [urlscan Search](https://urlscan.io/search/).
