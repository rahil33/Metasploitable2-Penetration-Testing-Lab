# Service Enumeration Analysis


## Tool Used

Nmap


## Objective

Analyze discovered services and identify possible security risks.


---

# Discovered Services


## FTP

Port:

21


Security Review:

FTP service was reviewed because outdated versions may expose authentication and remote access weaknesses.


---

## SSH

Port:

22


Security Review:

SSH was identified as a remote administration service.

Security considerations:

- Strong authentication
- Updated software versions
- Access restrictions


---

## SMB

Ports:

139, 445


Security Review:

SMB allows file and resource sharing.

Potential risks:

- Weak permissions
- Information disclosure
- Outdated versions


---

## HTTP

Port:

80


Security Review:

Web services require further testing for:

- Injection vulnerabilities
- Authentication flaws
- Configuration issues


---

# Conclusion

Enumeration helped identify exposed services and prioritize vulnerability research.
