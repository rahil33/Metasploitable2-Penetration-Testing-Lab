# Penetration Testing Methodology


## Overview

This document explains the penetration testing workflow followed during the Metasploitable2 security assessment.

Testing was performed inside an isolated lab environment using Kali Linux as the attacker machine.


---

# Phase 1: Reconnaissance


## Objective

Identify active services and understand the target attack surface.


## Activities

- Host discovery
- Port scanning
- Service enumeration
- Version detection


## Tool Used

Nmap


Output collected:

- Open ports
- Service versions
- Operating system details


---

# Phase 2: Vulnerability Research


## Objective

Identify known vulnerabilities affecting discovered services.


Activities:

- Reviewed exposed services
- Researched vulnerable versions
- Mapped services to known exploits


Tools:

- Searchsploit
- Exploit Database


---

# Phase 3: Exploitation Validation


## Objective

Confirm whether identified weaknesses were exploitable.


Tool:

Metasploit Framework


Process:

- Selected suitable exploit module
- Configured target information
- Executed exploit in authorized lab
- Verified access


---

# Phase 4: Reporting


Findings were documented with:

- Vulnerability description
- Security impact
- Evidence
- Remediation recommendations


---

# Conclusion

This methodology follows a structured penetration testing workflow from discovery to reporting.
