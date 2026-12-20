# Security Principles – TryHackMe

## 1. Overview

**Platform:** TryHackMe  
**Room:** Security Principles  
**Status:** Completed  
**Room Link:** https://tryhackme.com/room/securityprinciples

### Objective

The purpose of this room was to understand the fundamental principles of information security, different security models, security architecture, and methods used to protect information systems.

It introduced the CIA Triad, DAD Triad, Parkerian Hexad, Bell-LaPadula Model, Biba Model, Clark-Wilson Model, Defence-in-Depth, Zero Trust, and ISO/IEC 19249.

---

## 2. Understanding Security

Information security focuses on protecting valuable assets such as information, computers, networks, applications, and services.

Perfect security is not achievable. Instead, organisations identify potential weaknesses and implement security controls to reduce risks.

### Important Security Terminology

| Term | Description |
|---|---|
| Asset | Anything valuable that needs protection, such as data, systems, or devices. |
| Vulnerability | A weakness in a system that could be exploited. |
| Threat | A potential danger that could exploit a vulnerability. |
| Risk | The possibility and potential impact of a threat exploiting a vulnerability. |
| Security Control | A measure used to prevent, detect, or reduce security risks. |

---

## 3. CIA Triad

The CIA Triad is one of the most important foundations of information security. It consists of three main principles.

### 3.1 Confidentiality

Confidentiality ensures that information is accessible only to authorised individuals or systems.

**Security mechanisms:**
- Authentication and access control.
- Encryption.
- Role-Based Access Control (RBAC).
- Multi-Factor Authentication (MFA).
- Least Privilege.

**Example:** Only authorised hospital employees should be able to access patients' medical records.

### 3.2 Integrity

Integrity ensures that information remains accurate, complete, and trustworthy. It also helps detect unauthorised modifications.

**Security mechanisms:**
- Hashing.
- Digital signatures.
- File Integrity Monitoring (FIM).
- Audit logs.
- Change management.

**Example:** An attacker should not be able to modify a customer's bank balance without authorisation.

### 3.3 Availability

Availability ensures that systems, applications, and information remain accessible to authorised users whenever required.

**Security mechanisms:**
- Regular backups.
- Redundant systems.
- Disaster recovery.
- Load balancing.
- Protection against Denial-of-Service (DoS) attacks.

**Example:** An online banking service should remain accessible to customers when they need to perform transactions.

---

## 4. Security Concepts Beyond CIA

### Authenticity

Authenticity ensures that information, documents, or communications originate from the source they claim to represent.

**Example:** Verifying a digital certificate to confirm the identity of a website.

### Non-Repudiation

Non-repudiation provides evidence that a particular action or transaction was performed by a specific entity. It helps prevent someone from later denying their involvement.

**Example:** A digitally signed electronic transaction can provide evidence of who authorised it.

---

## 5. Parkerian Hexad

The Parkerian Hexad is an information security model consisting of six security elements.

| Element | Description |
|---|---|
| Confidentiality | Protects information from unauthorised disclosure. |
| Integrity | Protects information from unauthorised modification. |
| Availability | Ensures information and services remain accessible. |
| Authenticity | Ensures information comes from a genuine source. |
| Utility | Ensures information is useful and can be accessed in a meaningful form. |
| Possession | Protects information from unauthorised taking, copying, or control. |

**Important examples:**

- Utility: Encrypted data may be available on a storage device, but without the decryption key, it cannot be used.
- Possession: An attacker stealing a backup drive results in the organisation losing physical possession of its information.

The Parkerian Hexad expands the traditional CIA Triad by considering additional aspects of information security.

---

## 6. DAD Triad

The DAD Triad describes three types of security violations that are opposite to the CIA principles.

| DAD Principle | Related CIA Principle | Description |
|---|---|---|
| Disclosure | Confidentiality | Unauthorised exposure of sensitive information. |
| Alteration | Integrity | Unauthorised modification of information. |
| Destruction/Denial | Availability | Destruction of data or prevention of access to services. |

**Practical examples:**

1. Disclosure: An attacker steals customer information and publishes it online.
2. Alteration: An attacker modifies patient records without permission.
3. Destruction/Denial: An attacker makes a hospital database unavailable.

Organisations must protect against all three types of attacks while maintaining a balance between confidentiality, integrity, and availability.

---

## 7. Security Models

Security models provide structured rules and methods for protecting information and enforcing security policies.

### 7.1 Bell-LaPadula Model

The Bell-LaPadula model focuses on protecting confidentiality, particularly in systems that use different security classification levels.

Its main properties are:

- **Simple Security Property – No Read Up:** A user cannot read information above their authorised security level.
- **Star Security Property – No Write Down:** A user cannot write information to a lower security classification level.
- **Discretionary Security Property:** Access permissions are managed using an access matrix that defines which subjects can read or write particular objects.

**Example:** An employee with Secret clearance cannot read a Top Secret document.

### 7.2 Biba Integrity Model

The Biba model focuses on maintaining data integrity and preventing unauthorised or untrusted modifications.

Its main properties are:

- **Simple Integrity Property – No Read Down:** A higher-integrity subject cannot read information from a lower-integrity level.
- **Star Integrity Property – No Write Up:** A lower-integrity subject cannot modify information at a higher-integrity level.

**Example:** A trusted financial application should not accept unverified data from an untrusted source.

### 7.3 Clark-Wilson Model

The Clark-Wilson model focuses on maintaining data integrity through controlled and authorised procedures.

Important concepts:

- **Constrained Data Items (CDI):** Data whose integrity must be protected.
- **Unconstrained Data Items (UDI):** Data that has not yet been validated or is outside the protected data set.
- **Transformation Procedures (TP):** Approved operations used to modify protected data.
- **Integrity Verification Procedures (IVP):** Procedures that verify whether protected data maintains its integrity.

**Example:** A bank teller must use an authorised banking application to modify customer account balances rather than directly changing database records.

### Comparison of Security Models

| Model | Main Focus | Key Principle |
|---|---|---|
| Bell-LaPadula | Confidentiality | No Read Up, No Write Down |
| Biba | Integrity | No Read Down, No Write Up |
| Clark-Wilson | Integrity | Controlled and verified data modification |

---

## 8. Defence-in-Depth

Defence-in-Depth is a security strategy that uses multiple layers of protection instead of relying on a single security mechanism.

If one security control fails, additional controls can help prevent an attacker from compromising the entire system.

**Examples of security layers:**

1. Physical security – Restricting access to server rooms.
2. Network security – Firewalls and network segmentation.
3. Endpoint security – Antivirus and Endpoint Detection and Response (EDR).
4. Access security – Authentication and authorisation.
5. Application security – Secure coding and vulnerability testing.
6. Data security – Encryption and regular backups.
7. Monitoring – Logging and intrusion detection.

**Example:** Even if an attacker obtains a user's password, Multi-Factor Authentication and network access restrictions can provide additional protection.

---

## 9. ISO/IEC 19249

ISO/IEC 19249:2017 introduces architectural and design principles for developing secure products, systems, and applications.

### 9.1 Five Architectural Principles

| Principle | Description |
|---|---|
| Domain Separation | Divides system components into separate security domains with their own permissions and security boundaries. |
| Layering | Organises systems into different layers so security policies can be applied and verified at each level. |
| Encapsulation | Hides internal implementation details and provides controlled methods or interfaces for accessing data. |
| Redundancy | Uses duplicate components or resources to maintain availability and improve resilience when failures occur. |
| Virtualization | Uses virtual environments to isolate workloads and provide controlled execution environments. |

### 9.2 Five Design Principles

**1. Least Privilege**

Users and applications should receive only the permissions necessary to perform their assigned tasks.

Example: A sales employee should have access to product information and prices, but not confidential financial records.

**2. Attack Surface Minimisation**

Reduce the number of possible entry points an attacker could exploit.

Example: Disable unnecessary services, remove unused applications, and close unused network ports.

**3. Centralized Parameter Validation**

Validate input parameters through a centralised mechanism to reduce inconsistent validation and prevent malicious input from reaching application components.

Example: A web application can use a shared validation library to check submitted form data.

**4. Centralized General Security Services**

Use centralised security services for common security functions such as authentication and access management.

Example: Active Directory can centrally manage user accounts and authentication across a Windows network.

**5. Preparing for Error and Exception Handling**

Systems should handle unexpected errors securely without exposing sensitive information or creating additional vulnerabilities.

Example: A firewall should be designed to fail securely rather than automatically allowing unauthorised traffic if a failure occurs.

---

## 10. Trust but Verify vs Zero Trust

### Trust but Verify

This principle means that an entity may be trusted, but its activities should still be monitored and verified.

Security monitoring, logs, proxy systems, and intrusion detection mechanisms help identify suspicious activities.

**Example:** A security analyst reviews a contractor's laptop activity logs to check whether unusual data transfers occurred.

### Zero Trust

Zero Trust follows the principle:

**Never Trust, Always Verify.**

It assumes that no user, device, or application should automatically receive access simply because it is inside an organisation's network.

Important concepts:

- Continuous verification.
- Strong authentication.
- Least-privilege access.
- Device security checks.
- Microsegmentation.
- Restricted resource access.

**Example:** A contractor's laptop must authenticate and satisfy access policies before connecting to an internal file server.

### Microsegmentation

Microsegmentation divides a network into smaller isolated segments. Access between these segments is controlled through authentication and access policies.

This helps restrict lateral movement if an attacker compromises one system.

### Comparison

| Trust but Verify | Zero Trust |
|---|---|
| Trust exists but activities are checked. | Trust is never automatic. |
| Monitoring and logging are important. | Verification is required before resource access. |
| Suspicious activity can be detected through review. | Access is restricted through identity and security policies. |

---

## 11. Vulnerability, Threat, and Risk

These three concepts are closely related but have different meanings.

### Vulnerability

A weakness in a system, application, network, or configuration that could be exploited.

Example: An outdated web server containing an unpatched security flaw.

### Threat

A potential danger or actor that could exploit a vulnerability.

Example: An attacker scanning the internet for servers containing that known vulnerability.

### Risk

The likelihood of a threat exploiting a vulnerability combined with the potential impact on the organisation.

Example: If an outdated server contains a customer database, successful exploitation could result in sensitive information being stolen.

**Relationship:**

Vulnerability + Threat + Potential Impact = Security Risk

The organisation should evaluate the likelihood and impact and then implement suitable security controls.

---

## 12. Shared Responsibility Model

The Shared Responsibility Model explains how security responsibilities are divided between a cloud service provider and its customer.

The responsibilities depend on the cloud service model.

| Cloud Model | Provider's Responsibility | Customer's Responsibility |
|---|---|---|
| IaaS | Physical infrastructure, data centres, and virtualisation. | Operating systems, applications, configurations, and data. |
| PaaS | Infrastructure, operating systems, and managed platform. | Application code, application configuration, and data. |
| SaaS | Underlying infrastructure and application operation. | User accounts, access permissions, and data management. |

**Examples:**

- IaaS: Amazon EC2.
- PaaS: Azure App Service.
- SaaS: Microsoft 365.

Customers must understand their security responsibilities even when using cloud services.

---

## 13. Practical Learning and Key Takeaways

After completing this room, I developed an understanding of:

- The CIA Triad and its importance in information security.
- The DAD Triad and common security violations.
- Authenticity, Non-Repudiation, and the Parkerian Hexad.
- Security models including Bell-LaPadula, Biba, and Clark-Wilson.
- Defence-in-Depth and its multiple security layers.
- ISO/IEC 19249 architectural and design principles.
- Zero Trust, Trust but Verify, and microsegmentation.
- The differences between vulnerabilities, threats, and risks.
- The Shared Responsibility Model in cloud computing.

### Conclusion

This room provided a strong foundation in information security principles and security architecture. I learned how organisations protect sensitive information, maintain system integrity, ensure availability, and reduce security risks through different models and security controls.

Understanding these principles is important for further learning in cybersecurity, particularly Security Operations Center (SOC) operations, vulnerability assessment, penetration testing, and network security.

---

## 14. Reference

- TryHackMe – Security Principles: https://tryhackme.com/room/securityprinciples
- ISO/IEC 19249:2017 – Security techniques and architectural principles.


---

# Pentesting Fundamentals – TryHackMe

## 15. Overview

**Platform:** TryHackMe  
**Room:** Pentesting Fundamentals  
**Status:** Covered  
**Room Link:** https://tryhackme.com/room/pentestingfundamentals

### Objective

This room introduces the purpose of penetration testing and the ethical responsibilities and methodologies followed during an authorised security assessment. It also explains different testing approaches and provides a practical penetration-testing exercise.

## 16. What Is Penetration Testing?

Penetration testing (pentesting) is an authorised attempt to assess the security of an organisation's systems, applications, or networks. A penetration tester uses techniques similar to those used by malicious attackers to identify weaknesses before they can be exploited.

The purpose is to evaluate security controls, identify vulnerabilities, understand their potential impact, and help the organisation improve its defences.

**Key point:** A penetration test must be performed with the system owner's permission and within an agreed scope.

## 17. Penetration Testing Ethics

Penetration testing is different from unauthorised hacking because it is conducted with permission and follows agreed rules.

### Types of Hackers

| Type | Description |
|---|---|
| White Hat | Uses security skills legally and with authorisation to identify and help fix weaknesses. |
| Grey Hat | May identify or exploit weaknesses without consistently following legal or ethical requirements. |
| Black Hat | Uses hacking skills for malicious or unauthorised purposes, such as stealing data or causing damage. |

### Rules of Engagement (ROE)

Rules of Engagement is a document agreed before a penetration test. It defines the conditions under which the assessment may take place.

Its three main areas are:

1. **Permission:** Provides explicit authorisation to conduct the assessment.
2. **Test Scope:** Identifies the systems, applications, or other targets that are included.
3. **Rules:** Defines permitted and prohibited testing techniques and any restrictions.

ROE helps ensure that the assessment remains authorised, controlled, and within the agreed boundaries.

## 18. Penetration Testing Methodologies

A penetration-testing methodology provides an organised process for carrying out an assessment. The room introduces the following stages:

| Stage | Description |
|---|---|
| Information Gathering | Collecting information about the target, including information that is publicly available. |
| Enumeration / Scanning | Interacting with the target to identify systems, services, applications, and possible weaknesses. |
| Exploitation | Attempting to use an identified vulnerability to demonstrate its impact. |
| Privilege Escalation | Attempting to obtain a higher level of access after gaining an initial foothold. |
| Post-Exploitation | Assessing what access provides, considering other reachable systems, gathering relevant evidence, and preparing to report findings. |

### Methodology Frameworks

The room introduces several frameworks used for different assessment needs:

- **OSSTMM:** Open Source Security Testing Methodology Manual. It provides testing methodologies for areas such as telecommunications, wired networks, and wireless communications.
- **OWASP:** Open Web Application Security Project. It provides guidance and resources focused on testing the security of web applications and services.
- **NCSC Cyber Assessment Framework (CAF):** A framework for assessing the security and resilience of organisations providing important services. Its areas include data security, system security, identity and access control, resilience, monitoring, and response and recovery planning.

Framework selection depends on the type of target and the purpose of the assessment.

## 19. Black Box, White Box, and Grey Box Testing

These terms describe how much information about the target is provided to the penetration tester.

| Testing Type | Description |
|---|---|
| Black Box | The tester receives little or no internal information about the target before testing. |
| White Box | The tester is provided with detailed internal information, which may include source code or system documentation. |
| Grey Box | The tester receives limited information or access, combining aspects of black-box and white-box testing. |

The appropriate approach depends on the assessment objectives and the level of access agreed with the organisation.

## 20. Practical Exercise – ACME Penetration Test

The room includes a practical exercise based on a simulated penetration-testing engagement against ACME's infrastructure. The exercise brings the room's concepts together in a controlled learning environment.

The practical section reinforces the importance of following an organised testing process and working within the authorised engagement.

*Note: This documentation records the practical exercise at a high level; it does not claim specific vulnerabilities, commands, or findings that have not been documented here.*

## 21. Key Learning Outcomes

Through this room, I covered:

- The meaning and purpose of an authorised penetration test.
- The ethical and legal responsibilities of a penetration tester.
- The differences between White Hat, Grey Hat, and Black Hat hackers.
- The purpose and main sections of Rules of Engagement.
- The stages of a penetration-testing methodology.
- The purpose of OSSTMM, OWASP, and the NCSC Cyber Assessment Framework.
- The differences between Black Box, White Box, and Grey Box testing.
- The role of a practical penetration-testing engagement.

### Conclusion

Pentesting Fundamentals introduced the foundations of ethical penetration testing. It showed that a professional assessment is not simply about finding vulnerabilities; it also requires permission, a clearly defined scope, suitable methodology, and responsible reporting. These concepts provide a foundation for progressing to more practical penetration-testing activities.

## 22. Reference

- TryHackMe – Pentesting Fundamentals: https://tryhackme.com/room/pentestingfundamentals
