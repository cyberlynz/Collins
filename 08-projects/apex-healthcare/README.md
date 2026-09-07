# From Vulnerability to Compliance: Securing Legacy Systems at Apex Healthcare Solutions

## Project Overview

A practical cybersecurity capstone focused on assessing legacy systems, identifying security weaknesses, analysing risk, and developing remediation recommendations.

## Assessment Scope

The project includes intentionally vulnerable legacy systems used for security training and assessment practice.

### Systems assessed

- Kioptrix
- Metasploitable 2

### Security areas

- Network/service enumeration
- Vulnerability identification
- Exploitation validation in a controlled lab
- Risk analysis
- Security recommendations

## Key Vulnerabilities Investigated

### Kioptrix

- Apache mod_ssl remote-code-execution vulnerability — TCP 443
- Samba trans2open buffer overflow — TCP 139/445
- OpenSSH challenge-response authentication issue — TCP 22

### Metasploitable 2

- VSFTPD 2.3.4 backdoor — TCP 21
- MySQL weak/default credential exposure — TCP 3306
- Telnet plaintext remote-management exposure — TCP 23

## Recommended Report Structure

1. Executive Summary
2. Scope and Methodology
3. Asset / Service Enumeration
4. Vulnerability Findings
5. Evidence
6. Risk Analysis
7. Business / Security Impact
8. Remediation Recommendations
9. Verification Plan
10. Lessons Learned

## Evidence

Screenshots, command output, and supporting evidence should be added here as they are prepared.

## Responsible Use

All testing described in this project is limited to authorised training environments and intentionally vulnerable systems.