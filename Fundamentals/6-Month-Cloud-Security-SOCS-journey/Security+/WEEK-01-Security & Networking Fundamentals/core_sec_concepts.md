### Day 1-3: Core Security Concepts
**Study (4 hours/day):**
- **2 hours:** Professor Messer Security+ (FREE)
  - Videos: [CompTIA Security+ SY0-701 Training Course](https://www.professormesser.com/security-plus/sy0-701/sy0-701-video/sy0-701-comptia-security-plus-course/)
  - Topics: CIA Triad, Authentication vs Authorization, Risk Management
- **1 hour:** Practical exercises on TryHackMe (FREE tier)
  - Complete: "Introduction to Cyber Security" learning path
- **1 hour:** Documentation & Notes
  - Create GitHub repo: "cloud-security-journey"
  - Document daily learnings in markdown

**Project Start: Home Network Security Audit**
- Map your home network
- Document all devices
- Identify potential vulnerabilities
# 1
## General security concepts (12%)
Security controls: comparing technical, preventive, managerial, deterrent, operational, detective, physical, corrective, compensating, and directive controls.
## A security control Is something designed to give a system or digital asset the properties of CIA & Non-Repudiation.
 There are three main Security Control categories
 Technical - Implemented as a system such as firewalls, anti-malware and OS access control. They can also be referred to as logical controls.
 Operational - Implemented primarily by people rather than systems e.g security guards and training programs
 Managerial - These controls give oversight of the information system e.g risk identification tools or security policies.

 ## Security Control Functional Types
 Preventive - These controls act to eliminate or reduce the likelihood that an attack can succeed e.g ACLs, anti-malware. directives and standard operating procedures (sops) can be regarded as administrative versions of preventative controls.
 Detective - These controls may not deter access but will identify and record any attempted or successful intrusion e.g logs & audits
 Corrective - These controls act to eliminate or reduce the impact of an intrusion event e.g backups and patch management.
 Physical -  These include alarms, security cameras and guards and can be used to deter physical access to premises and hardware
 Deterrent - These controls can psychologically discourage an attacker from attempting an intrusion e.g signs and warnings of legal penalties.
 Compensating - These controls serve as a substitute for a principal control by a security standard and affords the same (or better) level of protection but uses a different methodology or technology.

  ## Security Roles & Responsibilities
 Security professionals must be competent in a wide range of disciplines from network to application design and procurement of security resources.
 Participate In Risk Assessments
 Source, Install And Configure Security Devices And Software
 Set Up And Maintain Document Access Control
 Monitor Audit Logs And Review User Privileges
 Manage Security-Related Incident Response And Reporting
 Create And Test Business Continuity And Disaster Recovery Plans
 Participate In Security Training And Education Programs
 
 A security policy is a formalized statement that defines how security will be implemented within an organization and can contain multiple individual policies.

 Overall internal responsibility might be allocated to a dedicated department run by a director of security, chief security officer or chief information security officer
 Managers may have responsibility for a domain such as building control, ict or even accounting.
 Security Operations Center (SOC)  - this is a location where security professionals monitor and protect critical information assets across other business functions such as finance, operations and marketing. typically employed by larger corporations such as government agencies or a healthcare company.
 Devsecops - Devops is a cultural shift within an organization to encourage much more collaboration between developers and system admins. Devsecops extends the boundary to security specialists reflecting the principle that security is a primary consideration at every stage of software development (known as shift left)
 Incident Response - A Dedicated Cyber Incident Response Team (Cirt) / Computer Security Incident Response Team (Csirt) / Computer Emergency Response Team (Cert) As  A Single Point-Of-Contact for the notification of Security Incidents

## Fundamental concepts: summarizing confidentiality, integrity, and availability (CIA); non-repudiation; authentication, authorization, and accounting (AAA); zero trust; and deception/disruption technology.

 ## 1.1 Introduction To Information Security
 Information security is based on the CIA and DAD triads. Information and cyber security professionals strive to accomplish the CIA triad.
 Confidentiality - Data is accessed by only those with the right permit and can be achieved with the use of encryption, passwords,
 biometrics, 2fa and so on.
 Integrity - This ensures that data has not been tampered or altered in any way with the use of hashing, checksums etc
 Availability - Data and resources are available to be accessed or shared at all times. This can be achieved with network access, server
 and data availability.

 Black hat hackers and cyber criminals aim for the DAD triad.
 Disclosure - Hwwwwere data is accessed by non-authorized users with the use of trojans, brute force attacks and theft
 Alteration - This means data has been compromised or tampered with. This can be attained by malware, viruses and attacks like sql
 injection.
 Deniability - This means data is not made available to those who need it with the use of attacks like dos and ddos as well as
 ransomware.

 Non-repudiation - means a subject cannot deny something such as creating, modifying or sending a resource
Change management: explaining business processes, technical implications, documentation, and version control.
Cryptographic solutions: using public key infrastructure (PKI), encryption, obfuscation, hashing, digital signatures, and blockchain.



### Day 01 : Professor Messer Security+ 
# Video 1/121: Intro
# Video 2/121: 