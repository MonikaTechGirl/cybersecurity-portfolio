# Linux Authentication Log Analysis

15 December 2026 | Praxexa simulated server rmg-web-02

## Practical exercises

| Exercise | Command | Purpose |
|---|---|---|
| 1.1 | `head -n 3 /var/log/auth.log` | Read timestamp, hostname, process/PID and message |
| Additional | `head -n 5 /var/log/syslog` | System events |
| Additional | `head -n 2 /var/log/dpkg.log` | Package upgrades |
| Additional | `head -n 4 /var/log/nginx/access.log` | HTTP requests and status codes |
| 1.2 | `head -n 10 /var/log/auth.log \| cut -d ' ' -f 1-3` | Extract timestamps |
| 1.3 | `grep "Aug 15 10:" /var/log/auth.log` | Filter one hour |
| 2.1 | `grep -c "Failed password" /var/log/auth.log` | Count failed password entries |
| 2.2 | `grep "Failed password" /var/log/auth.log \| grep "admin"` | Narrow to entries mentioning admin |

## Findings
The count returned **718 failed password entries**. After a conceptual hint, I recalled the command myself. Further filtering showed failed SSH attempts against invalid user `admin` from several documentation-range IP addresses: 198.51.100.202, 203.0.113.140, 192.0.2.44 and 203.0.113.88. Web access logs showed HTTP 404 responses to requests for `/wp-login.php` and `/.env`.

## Assessment
These patterns may suggest automated probing or brute-force activity, but do not establish malicious intent or successful compromise. Investigate successful logins, timestamps, usernames and source patterns before concluding. The simple admin filter matches text anywhere in a line, so inspect the actual username field.

## Learning transparency
This is a simulated beginner exercise, not a production incident. ChatGPT provided conceptual guidance, hints and verification. Original screenshots are selected separately; not yet attached to this repository.

Next exercise: Authentication Logs 2.3.
