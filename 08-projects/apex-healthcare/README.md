# From Vulnerability to Compliance: Securing Legacy Systems at Apex Healthcare Solutions

## Executive Summary

Apex Healthcare Solutions conducted an internal vulnerability assessment to identify weaknesses across two legacy systems, **Kioptrix** and **Metasploitable 2**, discovered running inside the organisation's environment.

The assessment identified **six vulnerabilities** involving outdated software, insecure network services, weak authentication mechanisms, and system misconfigurations. If not remediated, these weaknesses could increase the risk of unauthorized access, data breaches, service disruption, and regulatory compliance issues.

The assessment recommended a combination of technical security controls and administrative governance policies to strengthen the organisation's security posture.

---

## Assessment Scope

### Legacy System 1 — Kioptrix

Three vulnerabilities were identified:

| Vulnerability | Affected Service | Port | Risk |
|---|---|---:|---|
| Apache mod_ssl Remote Buffer Overflow | Apache Web Server | 80/443 TCP | High |
| Samba trans2open Remote Buffer Overflow | Samba SMB | 139/445 TCP | High |
| OpenSSH Challenge-Response Authentication | SSH | 22 TCP | Medium |

### Legacy System 2 — Metasploitable 2

Three vulnerabilities were identified:

| Vulnerability | Affected Service | Port | Risk |
|---|---|---:|---|
| VSFTPD v2.3.4 Backdoor Command Execution | FTP | 21 TCP | High |
| MySQL Weak Credential Access | MySQL Database | 3306 TCP | High |
| Telnet Authentication Flaw | Telnet | 23 TCP | High |

---

## Vulnerability Findings

### 1. Apache mod_ssl Remote Buffer Overflow

**Affected service:** HTTP/HTTPS Apache Web Server (TCP 80/443)

The system was running an outdated version of Apache with the mod_ssl module containing a known buffer overflow vulnerability. If left unpatched, it could allow attackers to compromise the affected server.

**Potential attacker goal:** Gain unauthorized control to access sensitive information, modify system configurations, or disrupt business operations.

**Risk assessment:** High likelihood, high impact — **High risk** because exploitation could result in unauthorized access and complete system compromise.

### 2. Samba trans2open Remote Buffer Overflow

**Affected service:** Samba SMB (TCP 139/445)

The Samba service was running a vulnerable version that allows remote attackers to execute arbitrary code, increasing the risk of unauthorized access and system compromise.

**Potential attacker goal:** Gain unauthorized access, compromise sensitive organisational data, or obtain elevated privileges.

**Risk assessment:** High likelihood, high impact — **High risk** due to an outdated, remotely exploitable vulnerability that could result in full system compromise.

### 3. OpenSSH Challenge-Response Authentication

**Affected service:** SSH (TCP 22)

The issue allows remote users to accurately enumerate valid system usernames based on server response times. The information could facilitate further attacks against the system.

**Potential attacker goal:** Harvest valid usernames to launch highly targeted attacks against organisational accounts.

**Risk assessment:** Medium likelihood, medium impact — **Medium risk** because attackers can use the information gathered to plan future attacks.

### 4. VSFTPD v2.3.4 Backdoor Command Execution

**Affected service:** FTP (TCP 21)

The installed version of VSFTPD contains an intentional, hardcoded malicious backdoor that could allow unauthorized users to gain shell access by sending a specially crafted username.

**Potential attacker goal:** Execute malicious commands, compromise sensitive organisational data, or disrupt normal system operations.

**Risk assessment:** High likelihood, high impact — **High risk** because the vulnerability could allow attackers to gain shell access and compromise the affected system.

### 5. MySQL Weak Credential Access

**Affected service:** MySQL Database (TCP 3306)

The database administrative account (`root`) was configured with a weak or default password, making it vulnerable to unauthorized access.

**Potential attacker goal:** Gain direct access to database tables to view, modify, or delete sensitive organisational data, including digital patient records.

**Risk assessment:** High likelihood, high impact — **High risk** because weak or default credentials make unauthorized access more likely.

### 6. Telnet Authentication Flaw

**Affected service:** Telnet (TCP 23)

Plaintext, unencrypted remote-management services were actively running. This increases the risk of unauthorized access if credentials are intercepted.

**Potential attacker goal:** Obtain valid user credentials to gain unauthorized access, compromise sensitive organisational data, or perform unauthorized administrative activities.

**Risk assessment:** Medium likelihood, high impact — **High risk** because attackers could intercept login credentials and gain unauthorized access to the system.

---

## Risk Summary

The assessment identified the following overall risk profile:

| Finding | Likelihood | Impact | Risk Rating |
|---|---|---|---|
| Apache mod_ssl Remote Code Execution | High | High | High |
| Samba trans2open Buffer Overflow | High | High | High |
| OpenSSH Challenge-Response Authentication | Medium | Medium | Medium |
| VSFTPD v2.3.4 Backdoor Command Execution | High | High | High |
| MySQL Weak Credential Access | High | High | High |
| Telnet Authentication Flaw | Medium | High | High |

The assessment identified **five High-risk findings and one Medium-risk finding**.

---

## Security Control Recommendations

### Apache mod_ssl Remote Code Execution

**Recommended control:** Implement a patch management process.

Apache and the mod_ssl component should be updated regularly so known security weaknesses are fixed as soon as patches become available. This reduces the risk of attackers exploiting the vulnerability to execute malicious code on the server.

### Samba trans2open Buffer Overflow

**Recommended control:** Implement a patch management process.

Keeping Samba updated removes known vulnerabilities. Disabling services that are not required also reduces the attack surface and limits possible entry points for attackers.

### OpenSSH Challenge-Response Authentication

**Recommended control:** Use multi-factor authentication and configure SSH securely.

Weak authentication methods should be disabled and stronger authentication controls enforced. This makes it more difficult for unauthorized users to gain access to the system.

### VSFTPD v2.3.4 Backdoor Command Execution

**Recommended control:** Remove the vulnerable version of VSFTPD and replace it with a trusted, updated version.

Security updates should also be applied regularly. This eliminates the backdoor and prevents attackers from executing unauthorized commands on the server.

### MySQL Weak Credential Access

**Recommended control:** Enforce a strong password policy and apply the principle of least privilege.

Users should create strong, unique passwords, and database accounts should only have the permissions necessary for their roles. This reduces the risk of unauthorized access to sensitive database information.

### Telnet Authentication Flaw

**Recommended control:** Disable Telnet and replace it with SSH.

Unlike Telnet, SSH encrypts usernames, passwords, and other transmitted data, making it much harder for attackers to intercept sensitive information during communication.

---

## GRC Policy Recommendations

The assessment also recommended four governance and security policies.

### 1. Patch Management Policy

Ensures Apex Healthcare Solutions software, operating systems, and applications are updated regularly. The assessment identified outdated software as the cause of several vulnerabilities on Kioptrix and Metasploitable 2, making regular patching necessary to reduce the risk of exploitation or service disruption.

This policy helps address vulnerabilities including Apache mod_ssl Remote Code Execution, Samba trans2open Buffer Overflow, and VSFTPD v2.3.4 Backdoor Command Execution.

### 2. Access Control Policy

Ensures only authorized users can access the organisation's systems and sensitive information. The assessment identified weaknesses that could allow an attacker access to the Kioptrix and Metasploitable 2 systems.

This policy helps mitigate MySQL Weak Credential Access, OpenSSH Challenge-Response Authentication, and Telnet Authentication Flaw.

### 3. Password and Authentication Policy

Ensures Apex Healthcare Solutions uses strong passwords and secure authentication methods to protect systems and data from attackers.

This policy helps mitigate MySQL Weak Credential Access, OpenSSH Challenge-Response Authentication, and Telnet Authentication Flaw.

### 4. Vulnerability Management Policy

Ensures Apex Healthcare Solutions regularly identifies, assesses, and fixes security vulnerabilities before they can be exploited.

This policy addresses all six vulnerabilities identified during the assessment:

- Apache mod_ssl Remote Code Execution
- Samba trans2open Buffer Overflow
- OpenSSH Challenge-Response Authentication
- VSFTPD v2.3.4 Backdoor Command Execution
- MySQL Weak Credential Access
- Telnet Authentication Flaw

---

## Business and Security Impact

If the identified weaknesses are not remediated, the assessment identified four major areas of concern:

- **Unauthorized Access:** Weak authentication and outdated services could allow malicious actors to access systems or sensitive information.
- **Data Breaches:** Exposure of patient and organisational data could have legal, financial, or operational consequences.
- **Service Disruption:** Successful attacks could cause system crashes and interrupt the availability of digital patient records.
- **Regulatory Compliance Violations:** Security weaknesses could lead to regulatory fines and damage the organisation's reputation.

---

## Overall Recommendations

Apex Healthcare Solutions can reduce the identified risks by combining technical controls with administrative governance:

**Technical Security Controls**

- Apply security patches.
- Upgrade outdated software.
- Disable insecure or unnecessary services.
- Strengthen access controls.

**Administrative Governance Policies**

- Establish and enforce a Vulnerability Management Policy.
- Establish and enforce a Patch Management Policy.
- Establish and enforce an Access Control Policy.
- Establish and enforce a Password and Authentication Policy.

---

## Conclusion

The vulnerability assessment showed that the two legacy systems, Kioptrix and Metasploitable 2, contain several security vulnerabilities that could expose Apex Healthcare Solutions to unauthorized access, data breaches, service disruption, and compliance issues if they are not addressed.

Urgent implementation of the recommended security controls and GRC policies would help reduce the risks associated with the identified vulnerabilities, protect sensitive healthcare information, improve the security posture of the legacy systems, and reduce the likelihood of similar issues occurring in the future.

---

## Skills Demonstrated

- Internal vulnerability assessment
- Vulnerability identification
- Risk assessment
- Security control recommendations
- Vulnerability management
- Patch management
- Access control
- Password and authentication management
- Security governance and policy recommendations
- Security reporting
- Business impact analysis

---

## Source Document

This project documentation is based on the **Apex Healthcare Solutions vulnerability assessment project report** provided for this portfolio.

## Responsible Use

The systems described in this project are legacy/intententionally vulnerable systems used within the assessment context. Security testing should only be performed in authorised environments or against systems for which permission to test has been provided.
