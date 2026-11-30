# Progress Tracker

Update after completing real learning or practical work. Watching a tutorial alone is not evidence of completion.

**Statuses:** Not started · Learning · Lab completed · Documented · Interview tested · Interview ready

## Current baseline

The initial baseline is based on the existing project history and prior tracker entries, not a fresh assessment of every skill. Reassess each item during practice.

| Topic | Status | Evidence / link | Next action |
|---|---|---|---|
| SDLC and software delivery lifecycle | Learning | Study notes expanded with beginner-first diagrams, glossary and e-portfolio mapping; 56-question bank exists. No unaided assessment recorded yet. Agentic SDLC is indexed as a planned module, not completed study. | Map a real project to all seven stages; complete model comparison and 15-question oral drill; then study the Agentic SDLC roadmap |
| Linux and OS | Learning | Linux foundations chapter, command-practice routine and topic-limited interview/scenario bank added. Introductory storage concepts and inspection commands plus `who`/`whoami` and `uname`/`uptime` comparisons are documented; practical output review is pending. | Run the read-only storage inspection; then study links, user switching, SSH/SCP, safe shutdown/reboot, memory, logs and networking |
| Networking | Not started | No current assessment recorded | LAB-NET-01: DNS, TCP, HTTP/TLS and packet path |
| Git and GitHub | Learning | Existing GitHub project and branch workflows | Conflict resolution and recovery |
| Bash | Learning | Existing scripting practice | Tested operational script |
| Python | Learning | Existing Python/API project work | Tested API / JSON automation utility |
| AWS IAM | Learning | Existing AWS and IAM preparation | Safe policy analysis and least-privilege review |
| AWS VPC / networking | Learning | Existing VPC, NAT and security-group work | Route and subnet connectivity drills |
| EC2 / S3 / CloudWatch | Learning | Existing AWS hands-on work and emulator | Service notes and troubleshooting drills |
| Docker | Learning | Existing Docker and Compose projects | LAB-DOCKER-01: rebuild and debug Compose application |
| CI/CD | Learning | Existing GitHub Actions preparation | LAB-CICD-01: tested pipeline |
| Kubernetes | Not started | Planned next learning area | LAB-K8S-01: workload and service failure drills |
| Terraform | Not started | Planned learning area | LAB-IAC-01: plan, state, modules and drift |
| Observability | Not started | No verified practical evidence recorded | Metrics, logs, traces and alerting lab |
| SRE / incident response | Not started | No verified incident analysis recorded | LAB-SRE-01 and original incident analysis |
| Cloud security | Learning | Existing IAM/security preparation | Authorized isolated lab and threat-model notes |
| FinOps | Not started | No verified cost-analysis evidence recorded | Cost drivers, budgets and tagging |
| Agent architecture / tool calling | Learning | Existing AI/agent exploration | LAB-AI-01 read-only agent |
| AI infrastructure / GPU serving | Not started | Local model experimentation is a starting point, not production serving evidence | Measure local inference and document bottlenecks |
| RAG / MLOps | Not started | No verified project evidence recorded | Build retrieval and evaluation lab |
| Agent safety / evaluation | Not started | Existing safety model is documented | Add test cases, approval gates and audit evidence |
| Projects / portfolio | Learning | Existing project portfolio | Verify README, architecture, tests, demo and limitations |
| Interview preparation | Learning | Interview repository and question bank indexed | Begin timed oral drills and score weak answers |
| Job search | Learning | Target roles and company research already underway | Track targeted applications, contacts and follow-ups |

## Dashboard

Use [the interactive dashboard](dashboard/index.html) for visual progress. It stores edits in browser local storage; export the progress JSON and manually update dashboard/progress.json when you want to commit the new baseline to GitHub.

## Integration backlog

| Component | Status | Next action |
|---|---|---|
| Curated resource index | Documented | Review links and maintenance quarterly |
| Practical lab backlog | Documented | Complete P0 labs and attach evidence |
| Engineering case-study backlog | Documented | Analyse primary incident reports |
| Interview intelligence | Documented | Start topic practice and company log |
| Skill and tool matrix | Documented | Prioritize P0 gaps and attach evidence |
| Question bank | Documented | Attempt questions unaided and record weak areas |
| Scenario playbook | Documented | Score scenario responses and repeat weak cases |
| AI infrastructure curriculum | Documented | Complete AI-01 and AI-06 local labs |

## Daily log

| Date | Focus | Practical evidence | Questions attempted | Result / gaps | Next session |
|---|---|---|---:|---|---|
| 2026-11-20 | SDLC fundamentals, lifecycle models and DevOps/CI/CD connection | Study notes and interview question bank added; applied lab pending | 0 | Learning started; need model comparison, project mapping and oral assessment | Complete SDLC project map and 15-question drill |
| 2026-11-23 | Linux foundations through package management; SDLC documentation refresh | Added Linux foundations chapter, glossary, diagrams, daily command routine and 76-question/15-scenario practice bank; expanded SDLC notes with glossary, lifecycle diagram and e-portfolio example. User's older Foundation notes reviewed and technical inaccuracies corrected. No new lab completion or interview score claimed. | 0 | Concepts documented; commands, package lab, SDLC project mapping and oral interview practice still need evidence | Continue Linux with storage/memory/logs/networking; run daily command drills; then complete SDLC and Linux scenario assessments |
| 2026-11-30 | Linux storage foundations and curriculum gap review | Documented the introductory disk/partition/filesystem/mount/inode lesson, storage inspection commands, capacity troubleshooting sequence and a read-only WSL exercise. Added brief `who`/`whoami` and `uname`/`uptime` comparisons. Added the Agentic SDLC roadmap and explicitly separated planned lessons (links, `su`, SSH/SCP, shutdown/reboot) from completed study. No practical lab, EC2 connection, file transfer or interview assessment is claimed. | 0 | Storage command output has not been reviewed; hard/soft links, user switching, remote administration, shutdown/reboot, memory and Agentic SDLC remain to be taught | Run the read-only storage exercise; continue with hard/soft links, then users/session identity, SSH/SCP and safe system administration; study Agentic SDLC after SDLC revision |

## Weekly review

| Review | Topics reviewed | Labs completed | Mock interview result | Biggest gaps | Next priorities |
|---|---|---:|---|---|---|
| Review 1 | | | | | |
| Review 2 | | | | | |
| Review 3 | | | | | |
| Review 4 | | | | | |

## Evidence rules

- Keep links to commits, tests, lab outputs, diagrams and sanitized demos.
- Distinguish local/emulated success from a real cloud deployment.
- Never publish secrets, tokens, private keys, state files or sensitive account details.
- Mark Interview ready only after independent explanation, implementation and troubleshooting.
