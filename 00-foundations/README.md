# 00 — Foundations

The operating-system and network knowledge expected across Cloud, DevOps, SRE and Platform roles.

## Software delivery lifecycle
- [SDLC study notes](SDLC.md) — beginner-first lifecycle explanation, seven stages, models, DevOps/CI/CD, DevSecOps, glossary, diagrams and e-portfolio example.

## Linux foundations covered so far
- [Linux foundations chapter](LINUX-FOUNDATIONS.md) — OS and Linux architecture, filesystem, command-line operations, text processing, users/groups/permissions, processes/signals, systemd, APT, and introductory storage concepts (disk/partition/filesystem/mount/inode plus inspection commands; practical verification pending).
- [Daily Linux command practice](LINUX-DAILY-COMMAND-PRACTICE.md) — safe 15–20 minute revision loop and weekly rotation.
- [Linux interview questions and scenarios](../12-interview-preparation/linux-foundations-interview-questions.md) — topic questions and troubleshooting prompts for the material studied so far.

## Topics
- Linux architecture, boot, filesystem, permissions, users and groups.
- Storage foundations: disks, partitions, filesystems, mount points, inodes and capacity/inode inspection.
- Upcoming Linux lessons: hard vs symbolic links; `su` and session identity; `uname`/`uptime` and load averages; SSH/SCP; safe shutdown/reboot; memory and swap.
- Processes, threads, signals, systemd, services, logs and scheduling.
- CPU, memory, swap, storage, inodes, I/O and kernel troubleshooting.
- DNS, IP addressing, CIDR, routing, ARP, ICMP, TCP, UDP and ports.
- HTTP/HTTPS, TLS, certificates, proxies, NAT, firewalls and load balancing.
- SSH, remote access, packet capture and troubleshooting methodology.

## Practical tools
Linux CLI, Bash, systemd, journalctl, ps, top, free, df, du, lsof, ss, ip, dig, curl, openssl, tcpdump, Wireshark and traceroute.

## Interview and lab path
Use [the skill matrix](../SKILL-MATRIX.md), questions 1–40 in the [question bank](../INTERVIEW-QUESTION-BANK.md), scenarios 1–20 in the [scenario playbook](../SCENARIO-PLAYBOOK.md), and [LAB-LNX-01 / LAB-NET-01](../15-practical-labs/README.md).

**Exit gate:** diagnose a host issue and a network-path issue from evidence, then explain the commands and likely failure modes.
