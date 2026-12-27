# Securing Legacy Systems at Apex Healthcare Solutions

## Executive Summary

For my capstone project, I assessed two intentionally vulnerable legacy-system environments, Kioptrix and Metasploitable 2, using a practical vulnerability-assessment approach. I reviewed exposed services, investigated known weaknesses, considered their potential impact, and documented remediation recommendations.

My assessment identified six vulnerabilities across the two lab systems. The issues covered outdated software, insecure network services, weak authentication, and system misconfiguration. If similar weaknesses were present in a real organisation, they could increase the risk of unauthorised access, data exposure, or service disruption.

I grouped the potential business impacts into the following areas:

- **Unauthorised access:** Weak authentication and vulnerable services could provide an attacker with a route into a system.
- **Data exposure:** Compromised services or accounts could expose sensitive organisational information.
- **Service disruption:** Successful exploitation could affect the availability or integrity of systems.
- **Governance and compliance concerns:** Inadequate patching and access controls could create operational and regulatory risks.

I recommend a combination of technical remediation and stronger security-management practices to reduce these risks.

## Assessment Scope and Method

I used the Kioptrix and Metasploitable 2 machines as controlled training targets for this assessment. The findings below relate to the versions and configurations present in those lab environments; they should not be interpreted as evidence about a live Apex Healthcare production network.

I reviewed the exposed services, matched observed versions and configurations to known weaknesses, considered the potential impact, and recorded practical remediation steps.

## Findings — Kioptrix

### 1. Apache mod_ssl Remote Buffer Overflow

- **Affected service:** Apache HTTP/HTTPS service (TCP ports 80 and 443).
- **Observation:** The lab system used an outdated Apache/mod_ssl configuration associated with a known buffer-overflow weakness.
- **Potential impact:** Depending on the vulnerable version and configuration, successful exploitation could compromise the affected service or host.
- **Recommendation:** Upgrade the affected web-server components to supported versions, apply security updates, and remove obsolete modules.

### 2. Samba trans2open Remote Buffer Overflow

- **Affected service:** Samba/SMB (TCP ports 139 and 445).
- **Observation:** The lab system exposed an outdated Samba service associated with the trans2open vulnerability.
- **Potential impact:** A vulnerable service could provide a route to remote code execution and system compromise.
- **Recommendation:** Upgrade Samba, disable SMB services that are not required, and restrict access to file-sharing services.

### 3. OpenSSH Challenge-Response Authentication Weakness

- **Affected service:** SSH (TCP port 22).
- **Observation:** The legacy SSH configuration was associated with a username-enumeration weakness through authentication response behaviour.
- **Potential impact:** An attacker could use discovered usernames to make subsequent account-targeting attempts more focused.
- **Recommendation:** Upgrade OpenSSH, disable obsolete authentication methods, and enforce secure authentication settings.

## Findings — Metasploitable 2

### 4. VSFTPD 2.3.4 Backdoor

- **Affected service:** FTP (TCP port 21).
- **Observation:** The lab image contained the known backdoored VSFTPD 2.3.4 release.
- **Potential impact:** The backdoor could provide unauthorised command execution and compromise of the affected host.
- **Recommendation:** Remove the affected package, install software from a trusted and supported source, and disable FTP if it is not required.

### 5. Weak MySQL Credentials

- **Affected service:** MySQL (TCP port 3306).
- **Observation:** The lab database used weak or default administrative credentials.
- **Potential impact:** An unauthorised user could access database contents and potentially modify or delete records.
- **Recommendation:** Set strong, unique credentials, remove default accounts where appropriate, restrict database network access, and apply least-privilege permissions.

### 6. Insecure Telnet Service

- **Affected service:** Telnet (TCP port 23).
- **Observation:** The lab system exposed Telnet, which does not encrypt authentication data or session traffic.
- **Potential impact:** Credentials and session information could be intercepted by an attacker with access to the relevant network traffic.
- **Recommendation:** Disable Telnet and use SSH with secure configuration instead.

## Risk Assessment

I rated the findings based on their potential likelihood and impact in the assessed lab context. These are qualitative ratings for this exercise, not formal ratings for a production environment.

| Finding | Likelihood | Impact | Risk rating | Reason |
|---|---|---|---|---|
| Apache mod_ssl buffer overflow | High | High | High | The outdated component is associated with a remotely exploitable weakness. |
| Samba trans2open buffer overflow | High | High | High | The exposed legacy service is associated with a serious remote compromise risk. |
| OpenSSH authentication weakness | Medium | Medium | Medium | Username enumeration could support further targeted account attacks. |
| VSFTPD 2.3.4 backdoor | High | High | High | The affected lab release contains a known backdoor. |
| Weak MySQL credentials | High | High | High | Weak administrative credentials could expose database contents. |
| Insecure Telnet service | Medium | High | High | Unencrypted authentication traffic could expose credentials. |

## Remediation Recommendations

| Area | Recommendation | Expected security benefit |
|---|---|---|
| Patch management | I recommend updating Apache, mod_ssl, Samba, OpenSSH, and other outdated components. | Reduces exposure to known vulnerabilities in unsupported software. |
| Service hardening | I recommend disabling services and modules that are not required. | Reduces the system's attack surface. |
| Authentication | I recommend strong unique passwords, secure authentication methods, and least-privilege access. | Makes unauthorised account and database access more difficult. |
| Secure administration | I recommend replacing Telnet with SSH and restricting administrative access to trusted networks. | Protects management traffic and reduces exposure. |
| Vulnerability management | I recommend repeating assessments after remediation and tracking outstanding findings. | Helps confirm that weaknesses have been addressed and identifies regressions. |

## Security Management Recommendations

Based on the issues I identified, I recommend that an organisation operating legacy systems maintain clear procedures for:

1. **Patch management:** Track software versions, prioritise security updates, and replace unsupported components.
2. **Access control:** Limit access to authorised users and assign only the permissions required for each role.
3. **Password and authentication management:** Require strong, unique credentials and secure authentication methods.
4. **Vulnerability management:** Perform regular assessments, document findings, assign remediation owners, and verify fixes.

## Conclusion

Through this capstone, I assessed two legacy training systems and documented six security weaknesses involving outdated services, insecure protocols, and weak authentication. I also considered how these issues could affect confidentiality, integrity, and availability if similar weaknesses existed in a real environment.

The main lesson I took from this assessment is that identifying a vulnerability is only part of the work. I also need to explain its potential impact, support the finding with evidence, recommend a practical fix, and verify the result after remediation.

All testing described in this report was conducted within the controlled training environments used for the capstone.
