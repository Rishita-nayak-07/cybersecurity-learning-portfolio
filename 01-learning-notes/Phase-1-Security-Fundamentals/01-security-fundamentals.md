# Cybersecurity Fundamentals — Detailed Notes

## 1. Introduction to Cybersecurity

**Cybersecurity** is the practice of protecting systems, networks, programs, data and users from digital attacks.

**Why it matters:**
- Organisations depend on data and connectivity and its safety.
- Attackers are persistent and nowadays increasingly automated.
- Security is a business risk problem, not just a technical one.

**Core goals:**
- Protect **confidentiality, integrity and availability** of information.
- Enable the business to operate safely without any risk or minimal risk.
- Detect and respond when and if an attack happens despite prevention.

**Common attacker motivations:** financial gain, espionage, hacktivism, disruption, curiosity/status, insider grievance.

---

## 2. Information Security vs Cybersecurity

**Information Security (InfoSec):**
- Protects **information in any form** — digital, paper, verbal, physical.
- Concerned with confidentiality, integrity and availability of information assets.
- Includes physical document security, personnel security, policies, classification, and non-digital records.

**Cybersecurity:**
- A **subset of InfoSec** focused on protecting systems, networks, devices, applications and data **in cyberspace** — i.e., electronic/digital environments.
- Deals with technical threats: malware, network intrusions, phishing, exploits, cloud misconfiguration.

**Relationship:**
- Cybersecurity is a subset of Information Security.
- InfoSec is the umbrella term while cybersecurity is the digital/technical part of it.
- Example: a locked filing cabinet with paper records is an InfoSec concern but firewall protecting a server is cybersecurity and therefore also InfoSec.

---

## 3. CIA Triad

The CIA Triad is the foundational model for information security.  

### Confidentiality
- **Definition:** Information is accessible only to those authorised to access it.
- **Threats:** unauthorised access, data breaches, eavesdropping, insider leaks, misconfigured permissions, shoulder surfing.
- **Controls:** encryption (at rest and in transit), access control (RBAC/ABAC), authentication (MFA), least privilege, data classification, DLP, need-to-know.
- **Example:** Encrypting a database so stolen backups are unreadable.

### Integrity
- **Definition:** Information is accurate, complete and has not been altered without authorisation.
- **Threats:** tampering, man-in-the-middle modification, malware, accidental corruption, unauthorised edits, replay attacks.
- **Controls:** hashing and digital signatures, checksums, version control, audit logs, write-protection, change management, input validation.
- **Example:** A digital signature on a software update so the client rejects altered packages.

### Availability
- **Definition:** Information and systems are accessible to authorised users when needed.
- **Threats:** DDoS, ransomware, hardware failure, power outage, natural disaster, misconfiguration, insider sabotage.
- **Controls:** redundancy, backups (3-2-1 rule), failover, load balancing, DDoS mitigation, UPS/generators, disaster recovery and business continuity plans, patching.
- **Example:** Offline backups that let a company restore after ransomware.

---

## 4. Security Principles

General guiding principles used to design and evaluate security:

- **Least Privilege:** give users/processes only the access needed to do their job, for only as long as needed.
- **Defence in Depth:** layered controls so failure of one layer doesn't mean total compromise.
- **Separation of Duties:** no single person controls an entire critical process  
- **Need to Know:** access to information limited to those who require it for their role.
- **Fail Safe / Fail Secure:** on failure, systems default to a secure state  
- **Minimise Attack Surface:** disable unused services, ports, accounts and software ro reduce the "surface area" of an attack.
- **Secure Defaults:** systems are configured securely unless deliberately changed.
- **Simplicity / Economy of Mechanism:** simpler designs are easier to verify and less error-prone, hence lesser vulnerabilites to expolit.
- **Complete Mediation:** every access request is checked against policy with no exceptions.
- **Open Design:** security should not depend on secrecy of the design but it should hold even if the attacker knows how it works.
- **Psychological Acceptability:** controls should be usable and if they are too burdensome, users will often avoid them.
- **Accountability / Non-repudiation:** actions can be traced to an identity and cannot be denied.
- **Zero Trust:** authenticate and authorise every request, assume "guilty until shown innocent".
- **Privacy by Design:** build privacy protections into systems from the very beginning.
- **Patch and Maintain:** keep systems updated and perform regular security checks.

---

## 5. Assets, Threats, Vulnerabilities and Risks

These four concepts form the core risk vocabulary.

**Asset:** anything of value to the organisation — data, systems, people, reputation, physical infrastructure, intellectual property.
- Example: customer database, payroll server, brand reputation.

**Threat:** anything that could cause harm to an asset — a potential cause of an unwanted incident.
- Can be natural (flood, fire), human (attacker, insider, mistake) or technical (malware, hardware failure).
- A **threat actor** is the person/group behind a threat.

**Vulnerability:** a weakness or flaw that a threat can exploit.
- Examples: unpatched software, weak password policy, misconfigured firewall, lack of input validation, untrained staff.
- Vulnerabilities may be technical, procedural or human.

**Risk:** the potential for loss or damage when a threat exploits a vulnerability against an asset.
- Commonly expressed as: **Risk = motive X methods X vulnerabilites**.

**Risk assessment:** identify assets → identify threats and vulnerabilities → assess likelihood and impact → prioritise → treat and monitor.

---

## 6. Attack Surface

The attack surface is the sum of all points where an attacker could try to enter or extract data from a system.

**Categories:**
- **Network attack surface:** open ports, exposed services, protocols, Wi-Fi, VPNs, cloud network endpoints.
- **Software attack surface:** applications, APIs, web forms, input fields, third-party libraries, OS components.
- **Physical attack surface:** USB ports, devices, server rooms, removable media, discarded hardware.
- **Human/social attack surface:** employees, phishing, social engineering, credentials, third-party vendors.

**Attack vectors** are the specific paths or methods used.

**Attack surface management:**
- Inventory assets and services.
- Disable unused ports, services, accounts and software.
- Apply least privilege and network segmentation.
- Patch and harden systems.
- Reduce exposed credentials and third-party access.
- Continuous monitoring and vulnerability scanning.

**Key idea:** You cannot defend what you don't know exists — asset inventory and visibility are prerequisites.

---

## 7. Threat Actors

Threat actors are individuals or groups who carry out attacks or pose threats.

**Types:**
- **Script Kiddies:** low skill, use existing tools/kits; opportunistic.
- **Hacktivists:** motivated by ideology or protest.
- **Cybercriminals:** financially motivated; ransomware, fraud, data theft, business email compromise.
- **State-sponsored:** well-resourced, patient and often nation-state backed.
- **Insiders:** employees, contractors or ex-employees with legitimate access.
- **Corporate spies:** corporate espionage.
- **Cyberterrorists:** disruption or intimidation.

**Attributes to consider:**
- Motivation  
- Skill level and resources
- Access they possess
- Patience
- Targets 

**Threat intelligence** helps profile actors:tactics, techniques and procedures (TTPs), often mapped to frameworks like MITRE ATT&CK.

---

## 8. Security Controls

Controls are safeguards or countermeasures used to reduce risk.  

### By function:
- **Preventive controls:** stop an incident from occurring.
  - Examples: firewalls, access control, encryption, antivirus, security awareness training, locks, MFA, patching.
- **Detective controls:** identify and alert when an incident occurs or is attempted.
  - Examples: IDS/IPS (detection), SIEM, log monitoring, audit trails, file integrity monitoring, CCTV, anomaly detection.
- **Corrective controls:** reduce impact and restore normal operations after an incident.
  - Examples: incident response plans, backups and restore, patching after compromise, account lockout recovery, disaster recovery, forensic investigation.

**Additional categories often included:**
- **Deterrent controls:** discourage attackers (warning banners, visible cameras, legal policies).
- **Compensating controls:** alternative controls when the primary is not feasible.
- **Recovery controls:** restore systems and data (backups, DR).
- **Directive controls:** specify required behaviour (policies, procedures, standards).

### By nature:
- **Administrative/managerial:** policies, procedures, training, background checks, segregation of duties.
- **Technical/logical:** firewalls, encryption, IAM, IDS, antivirus, configuration hardening.
- **Physical:** locks, fences, guards, CCTV, access cards, environmental controls.

---

## 9. Defence in Depth

A layered security strategy where multiple independent controls are placed across people, processes and technology so that if one layer fails, others still protect the asset.  

**Layers (typical):**
1. **Physical:** perimeter fences, locks, CCTV, guards, secure server rooms.
2. **Network:** firewalls, segmentation, IDS/IPS, VPNs, DMZ.
3. **Endpoint/Host:** antivirus/EDR, host firewall, patching, hardening, disk encryption.
4. **Application:** secure coding, input validation, authentication, WAF.
5. **Data:** encryption, classification, DLP, backups.
6. **Identity:** MFA, least privilege, IAM, privileged access management.
7. **People/Process:** training, policies, incident response, awareness.
8. **Monitoring/Detection:** SIEM, logging, SOC, threat hunting.

**Benefits:**
- Redundancy — attacker must defeat multiple layers.
- Supports detection and response, not just prevention.

**Caveats:**
- Complexity and cost; layers must be maintained and tested.
- Poorly integrated layers can create gaps or false confidence.

---

## 10. Principle of Least Privilege (PoLP)

Every user, process, application and system component should be granted only the minimum access rights — to resources, data and systems — necessary to perform its legitimate function, and only for the time required.

**Why it matters:**
- Limits damage from compromised accounts or malware.
- Reduces insider threat impact.
- Simplifies auditing and accountability.
- Supports compliance and separation of duties.
- Reduces accidental misuse.

**Implementation:**
- Role-Based Access Control (RBAC) or Attribute-Based Access Control (ABAC).
- Just-in-time (JIT) and just-enough access (JEA) for privileged tasks.
- Privileged Access Management (PAM) for admin accounts.
- Regular access reviews and recertification.
- Remove stale accounts and excessive permissions promptly (joiner-mover-leaver process).
- Separate admin accounts from daily-use accounts.
- Service accounts with minimal scopes; avoid shared credentials.
- Default deny; explicitly grant access.

**Related principles:**
- **Need to know** (information access) and **need to do** (system access).
- **Separation of duties** complements least privilege.
- **Zero Trust** enforces least privilege continuously.

**Common failures:**
- Over-provisioned accounts ("access creep").
- Shared admin passwords.
- Standing admin rights instead of temporary elevation.
- Forgotten test/service accounts.

 