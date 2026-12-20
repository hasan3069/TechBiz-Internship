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
