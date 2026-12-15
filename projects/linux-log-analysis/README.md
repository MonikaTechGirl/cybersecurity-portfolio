# Linux Log Analysis and Parsing
15 December 2026 | Praxexa | rmg-web-02

## Objective
Practice interpreting Linux logs and narrowing authentication investigations using command-line tools.

## 1.1 — Read the shape of a log line
```bash
head -n 3 /var/log/auth.log
```
The first three lines show SSH authentication failures on rmg-web-02, including nagios from 10.20.9.40. A traditional syslog entry contains timestamp, hostname, program/PID and message. Initially I used the hostname as a filename; correcting the path resolved the file-not-found error. SOC relevance: identify when, where and which service generated an event.

## Additional practice — System logs
```bash
head -n 5 /var/log/syslog
```
The output included successful logrotate activity, an EXT4 mount and fwupd refresh activity. System logs provide operational context and help distinguish routine maintenance from unexpected changes.

## Additional practice — Package logs
```bash
head -n 2 /var/log/dpkg.log
```
The output included archive unpack startup and a libssl3:amd64 upgrade from 3.0.2-0ubuntu1.15 to 3.0.2-0ubuntu1.16. Package logs help establish software change timelines and investigate patching or unexpected installations.

## Additional practice — Web access logs
```bash
head -n 4 /var/log/nginx/access.log
```
Requests included GET /portal/appointments (200), GET /wp-login.php (404), GET /.env (404) and POST /portal/api/session (200). The latter two sensitive-path probes of interest are /wp-login.php and /.env; a 404 indicates the requested resource was not found, not proof of compromise. HTTP method, path, status and source IP help contextualize web activity.

## 1.2 — Extract timestamps
```bash
head -n 10 /var/log/auth.log | cut -d ' ' -f 1-3
```
head selects the first ten lines; the pipe passes them to cut, which uses a space delimiter and selects fields 1–3. This extracts the timestamp for the displayed log format. Variable spacing can affect field extraction in other formats. SOC relevance: build event timelines.

## 1.3 — Filter a one-hour window
```bash
grep "Aug 15 10:" /var/log/auth.log
```
grep selects matching lines for the 10:00–10:59 hour on August 15. Visible events included failed nagios authentication from 10.20.9.40 and invalid user support from 192.0.2.44. This narrows investigation scope without modifying the source.

## 2.1 — Count failed logins
```bash
grep -c "Failed password" /var/log/auth.log
```
Result: 718 matching lines; exercise passed. The -c option counts matching lines, not unique users, IPs or confirmed attacks. An alternative is grep "Failed password" /var/log/auth.log | wc -l (not executed). systemctl --failed would show failed service units, not failed logins. Possible explanations include brute force, password spraying, misconfiguration or ordinary login errors. Correlate source IPs, usernames, timestamps and successful authentication before drawing conclusions.

## 2.2 — Narrow to a targeted account
```bash
grep "Failed password" /var/log/auth.log | grep "admin"
```
Visible results included failed attempts for invalid user admin from 198.51.100.202, 203.0.113.140, 192.0.2.44 and 203.0.113.88. These are documentation-range addresses in a simulated environment. The second grep matches text anywhere in the line, so inspect the actual username field. No total count or successful compromise was established.

## Key terminology
- Authentication — tapatybės patvirtinimas
- Timestamp — laiko žyma
- Hostname — įrenginio vardas
- PID — proceso identifikatorius
- Delimiter — skirtukas
- Pipe — komandų išvesties perdavimas
- Failed login — nesėkmingas prisijungimas
- Brute force — slaptažodžių spėjimas daugeliu bandymų
- Password spraying — kelių slaptažodžių bandymas prieš daug paskyrų
- False positive — klaidingas teigiamas aptikimas

## Conclusion and next step
This was a Praxexa simulated lab, not a production incident. The exercises demonstrate read-only log inspection, parsing, filtering and evidence-based interpretation. Optional kernel and rotated-log exercises are not recorded as completed. Next: Authentication Logs 2.3.
