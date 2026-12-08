# Praxexa — Linux Fundamentals

**Platform:** Praxexa  
**Learning track:** SOC Analyst  
**Progress verified:** 4 December 2026  
**Status:** Linux Fundamentals completed — 40/40 exercises passed (100%).

## 60-second summary

- **Problem:** Build Linux command-line foundations for defensive security.
- **My work:** Completed Praxexa Linux Fundamentals exercises covering shell, files, permissions and system inspection.
- **Outcome:** 40/40 exercises passed in the training platform; the full SOC track remains in progress.
- **Next step:** Continue Linux and SOC practice and document independently verified labs.

## Verified learning outcome

| Measure | Result |
| --- | --- |
| Linux Fundamentals exercises passed | 40/40 |
| Linux capability map | 100% |
| SOC Analyst track | In progress; GitHub Lab not yet unlocked |

## Selected exercise evidence

| Task | Command or answer shown | Screenshot evidence | Result |
| --- | --- | --- | --- |
| LINUX.1.3 | Reference: `ls -la` | Detailed listing visible; terminal command line is cropped. | Passed |
| LINUX.2.1 | `touch test.txt` | Command visible in the terminal. | Passed |
| LINUX.3.2 | `less /var/log/syslog` | Command and log output visible. | Passed |
| LINUX.4.2 | `grep -i "failed" /var/log/auth.log` | Command and failed SSH log entries visible; no event count inferred. | Passed |
| LINUX.5.2 | Worked answer: `find /usr/bin -perm -4000` | Worked answer and resulting paths visible; terminal command line is cropped. The setuid bit alone does not establish that a file is root-owned. | Passed |
| LINUX.6.2 | Worked answer: `ls -la /tmp/.cache`; visible executed command: `ls -l /tmp/.cache` | Two files listed. The screenshot does not show `-a` in the executed command. | Passed |
| LINUX.7.2 | Worked answer: `systemctl list-units --type=service --state=running` | Service list visible with 10 loaded units shown; terminal command line is cropped. | Passed |

## Scope

These screenshots document selected tasks in the Praxexa training simulation. They do not represent production-system work. The 40/40 result is the completed Linux Fundamentals package; it does not mean the full SOC Analyst track or a separate GitHub Lab project is complete.

## Skills covered

- Linux shell and filesystem navigation
- File and directory permissions
- Process fundamentals
- System history

This is an educational training achievement, not professional employment experience or an independent certification. Original screenshots are stored in a private Google Drive evidence folder; this repository contains written evidence only.
