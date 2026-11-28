# Jr. Pen 13.1. Host-Server Configuration

### Task 1 - Introduction

After gaining initial low-privileged access to a system, attackers use privilege escalation to move to administrative or root-level control, a critical phase in penetration testing. While this can be done through vulnerability-based escalation by exploiting unpatched software bugs, this room focuses on configuration-based escalation, which takes advantage of insecure administrator setups, such as weak file permissions, misconfigured services, or exposed plaintext credentials, making it a common and reliable attack vector even on fully patched systems.

### Task 2 - What Is a Configuration Review

A configuration review audits a system’s settings, permissions, services, and policies against a secure baseline to find setup mistakes rather than missing patches or software bugs. Conducted either as standalone hardening audits or during post-exploitation to escalate privileges, the exact same checks apply across all platforms, serving as a remediation checklist for defenders and an exploitation guide for attackers.

**Answer the questions below**

> Yay or Nay: a host that passes a vulnerability scan with no findings is guaranteed to have a secure configuration.
> 

Nay

### Task 3 - Security Baselines and Frameworks

A security baseline is a documented standard providing measurable rules for securely configuring a system. The two primary industry frameworks are **CIS Benchmarks** (consensus-driven guidelines split into practical Level 1 and stricter Level 2 profiles) and **DISA STIGs** (mandatory U.S. military standards ranked by severity from CAT I to CAT III). Broader compliance regulations like PCI-DSS, ISO 27001, and NIST 800-53 rely on these baselines for technical implementation, giving penetration testers a structured enumeration checklist and defensible criteria for reporting findings.

**Answer the questions below**

> In a DISA STIG, which severity category represents the highest risk?
> 

CAT I

### Task 4 - Automated Compliance Tooling

Automated compliance tools programmatically scan hosts against security baselines to save time at scale. Defensive tools, such as **Nessus** (remote compliance scanning), **Lynis** (local Unix/Linux auditing), **OpenSCAP** (standardized enterprise/government reporting), and **CIS-CAT** (official CIS Benchmark assessments), generate pass/fail reports for remediation, though penetration testers can also leverage them during engagements. Conversely, offensive enumeration tools like **LinPEAS**, **WinPEAS**, and **PowerUp** check for many of the same misconfigurations locally on compromised hosts, tailoring their output directly for privilege escalation rather than hardening.

**Answer the questions below**

> What commercial vulnerability scanner, developed by Tenable, includes compliance auditing functionality against CIS Benchmarks?
> 

Nessus

### Task 5 - Categories of Misconfiguration

Host misconfigurations that lead to privilege escalation fall into six main categories across operating systems: violating least privilege in user and group assignments, granting overly broad file and directory permissions (such as unnecessary Linux SUID binaries or writable Windows `PATH` folders), running background services with excessive privileges or hijackable unquoted paths, allowing low-privileged users to modify scripts or inject wildcards into privileged scheduled tasks and cron jobs, leaving plaintext credentials exposed in histories, registries, or configuration files, and expanding the attack surface through insecure network settings like binding internal services to all interfaces instead of localhost.

**Answer the questions below**

> What special permission bit on Linux causes an executable to run with the privileges of the file's owner?
> 

SUID

### Task 6 - Structured Enumeration Methodology

A structured, OS-agnostic enumeration methodology ensures comprehensive privilege escalation coverage across three phases: establishing situational awareness (identifying current user privileges, OS version, host role, and domain status), systematically auditing the six core misconfiguration categories (users/groups, file permissions, services, scheduled tasks, credential storage, and network settings), and finally prioritizing findings by directness and impact, including spotting chained vulnerabilities like a privileged cron job executing a world-writable script, while using automated tools like LinPEAS, WinPEAS, or compliance scan outputs to supplement rather than replace manual analysis.

**Answer the questions below**

> In the methodology described above, what is the first phase you should complete before checking for specific misconfigurations?
> 

situational awareness

### Task 7 - Reading a CIS Benchmark

Each CIS Benchmark recommendation follows a consistent structure, comprising a title, Level 1 or Level 2 profile applicability, description, security rationale, audit procedure, and remediation commands, that penetration testers can reverse-engineer to assess how failed checks lead to exploitation, whether as direct privilege escalation routes (such as cracking hashes from a readable `/etc/shadow` file), components of an exploit chain, or low-priority defense-in-depth gaps, while providing the underlying context needed to evaluate alerts from automated compliance scanners and offensive scripts like LinPEAS.

### Task 8 - Practical

The attached static site to this task contains the output of a CIS Benchmark audit run against three hosts:

- Two Linux servers (`linux-web-01` at `10.10.45.12` and `linux-db-02` at `10.10.45.20`, both assessed against the CIS Ubuntu Linux 24.04 LTS Benchmark v1.0.0)
- One Windows server (`win-dc-01` at `10.10.45.50`, assessed against the CIS Microsoft Windows Server 2022 Benchmark v3.0.0)

One of the Linux servers passes all checks. The other Linux server and the Windows server have multiple failing checks.

**Answer the questions below**

> On linux-web-01, what is the actual permission value observed on /etc/shadow in the failing check 7.1.5?
> 

0644

> On linux-web-01, how many world-writable files were detected by check 7.1.11?
> 

3

> On linux-web-01, what is the full path of the unexpected SUID binary found by check 7.1.13?
> 

/opt/admin-tools/logviewer

> On win-dc-01, what is the minimum password length currently configured, as reported by check 1.1.4?
> 

8

> On win-dc-01, what is the current value of the FilterAdministratorToken registry key, as reported by check 2.3.17.1?
> 

0x0

> How many total checks does linux-db-02 pass?
> 

8

### Task 9 - Conclusion

This room established the core principles of host and server configuration reviews, showing how configuration-based privilege escalation exploits setup flaws rather than software bugs, how standards like CIS Benchmarks and DISA STIGs define secure baselines, how tools such as Nessus, Lynis, OpenSCAP, and CIS-CAT scale compliance auditing across both defense and offense, and how six key misconfiguration categories (users/groups, file permissions, services, scheduled tasks/cron jobs, credential storage, and network configuration) anchor structured privilege escalation enumeration.
