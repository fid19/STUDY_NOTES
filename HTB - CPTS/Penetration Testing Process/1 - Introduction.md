# Penetration Test

---

> [!QUOTE] Occam's Razor
> "The most straightforward theory is preferable to all others of several sufficient possible explanations for the same state of facts. In other words: The simplest explanation is always the most probable."

Before attempting to exploit anything, we must complete **thorough information gathering**, keeping detailed notes along the way.

---

## What is a Penetration Test?

> [!DEFINITION] Penetration Test
> An **organized, targeted, and authorized attack** designed to test IT infrastructure and its defenders. Its primary goal is to **determine susceptibility to IT security vulnerabilities**.

A pentest aims to uncover and identify all vulnerabilities in the systems under investigation and improve the security for the tested systems.

| Stage                       | Description                                                                                                                                                                   |
| --------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1. Pre-Engagement           | Create all the necessary documents in the pre-engagement phase, discuss the assessment objectives, and clarify question                                                       |
| 2. Information Gathering    | After the pre-engagement phase, we access the existing companies websites, interact with web application function and the technologies in use                                 |
| 3. Vulnerability Assessment | With the information gathered, we can look for known vulnerabilities and investigate questionable features that may allow for unintended actions.                             |
| 4. Exploitation             | Once we have found potential vulnerabilities, we prepare our exploit code, tools, and environment and test the webserver for these potential vulnerabilities                  |
| 5. Post-Exploitation        | Once the target is exploited, we go to the information gathering phase and pillage for information, we try to escalate our privileges based on the information gotten         |
| 6. Lateral Movement         | If other servers and hosts in the internal network are in scope, we can try to move through the network and access other hosts and servers using the information we gathered. |
| 7. Proof-of-Concept         | We create a proof-of-concept that proves that these vulnerabilities exist and potentially even automate the individual steps that trigger these vulnerabilities               |
| 8. Post-Engagement          | The documentation is completed as formal report and presented to the client.                                                                                                  |




---

## Vulnerability Assessment vs. Penetration Test

> [!DEFINITION] Vulnerability Assessment/Analysis
> This helps identify, classify and prioritize vulnerabilities in network infrastructure, computer systems, and applications.

---

## Risk Management

The main goal of IT security **risk management** is to **identify, evaluate, and mitigate** risks that may damage or compromise the **Confidentiality, Integrity, and Availability** (CIA triad) of IT systems and data, reducing those risks to an acceptable level.

1.  **Inherent risk** is the level of risk that remains even when the appropriate security controls are in place. Companies can accept, transfer, avoid, or mitigate risks in various ways.

---

## Testing Methods

1.  **External Penetration Test**
2.  **Internal Penetration Test**

---

## Types of Penetration Testing

Here are the common types of penetration tests, categorized by the level of information provided to the testing team:

1.  **Blackbox Testing**
    * **Description:** The penetration testers are provided with only the most essential information, such as an **IP address** or a public-facing URL. This simulates an attack by an external, unauthorized entity with no prior knowledge of the target system.

2.  **Greybox Testing**
    * **Description:** Testers receive some additional information, such as **hostnames, network diagrams, subnet details, or user credentials for a standard account**. This mimics an insider threat or an attacker who has gained some initial access.

3.  **Whitebox Testing**
    * **Description:** All relevant information is disclosed to the testers. This includes **source code, system architecture diagrams, infrastructure details, and sometimes even direct access to internal documentation**. This approach is often used to perform comprehensive internal security audits and is sometimes called "crystal box" or "clear box" testing.

4.  **Red-Teaming**
    * **Description:** A comprehensive exercise that simulates a real-world adversary. It often includes **physical security testing and social engineering techniques** in addition to technical penetration testing (combining elements of blackbox, greybox, or whitebox). The goal is to test the organization's overall detection and response capabilities.

5.  **Purple-Teaming**
    * **Description:** This collaborative approach combines elements of red and blue teaming. While it can include the testing methodologies above, its primary focus is on **working closely with the defenders (blue team)**. The red team's attacks are performed with the intent of helping the blue team improve their detection, response, and overall defensive posture in real-time.

---

## Laws and Regulations

| Categories                                                                             | USA                                                           | Europe                                                | UK                               | \   |
| -------------------------------------------------------------------------------------- | ------------------------------------------------------------- | ----------------------------------------------------- | -------------------------------- | --- |
| **Protecting critical<br>information infrastructure &<br>personal data**               | Cybersecurity Information Sharing Act (**CISA**)              | General Data Protection Regulation (**GDPR**)         | Data Protection Act              |     |
| **Criminalizing malicious computer usage and unauthorized access to computer systems** | Computer Fraud and Abuse Act (**CFAA**)                       | Network and Information System Directive (**NISD 2**) | Computer Misuse Act 1990         |     |
| **Governing the use and disclosure of protected health information**                   | Health Insurance Portability & Accountability Act (**HIPAA**) |                                                       | Police & Justice Act 2006        |     |
| **Regulating the interception of electronic communications**                           | Electronic Communications Privacy Act (ECPA)                  | E-Privacy Directive 2002/58/EC                        | Human Rights Acts 1998 (**HRA**) |     |
| Prohibiting circumventing technological measures to protect copyrighted works          | Digital Millenium Copyright Act (**DMCA**)                    | Cybercrime Convention of the Council of Europe        |                                  |     |

## Ethical Hacking/Penetration Testing Guidelines

- [ ] Obtain written consent from the owner or authorized representative of the computer or network being tested.
- [ ] Conduct the testing within the scope of the consent obtained only and respect any limitations specified.
- [ ] Take measures to prevent causing damage to the systems or networks being tested.
- [ ] Do not access, use, or disclose personal data or any other information obtained during the testing without permission.
- [ ] Do not intercept electronic communications without the consent of one of the parties to the communication.
- [ ] Do not conduct testing on systems or networks that are covered by the Health Insurance Portability and Accountability Act (HIPAA) without proper authorization.


# Pre-Engagement

This is the stage of the actual of the penetration test, client informs us about what they need to be tested, and we explain in details how to make the test possible.
The entire pre-engagement process consists of three essential components

1. Scoping questionnaire
2. Pre-engagement meeting
3. Kick-off meeting

Before any of these can happen, an NDA (Non-Disclosure Agreement) must be signed by all parties.

| Type             | Description                                                                                                                    |
| ---------------- | ------------------------------------------------------------------------------------------------------------------------------ |
| Unilateral NDA   | This type of NDA obligates only one party to maintain confidentiality and allow the other party share the information received |
| Bilateral NDA    | Both parties have to maintain confidentiality                                                                                  |
| Multilateral NDA | A commitment to maintain confidentiality by more than two parties.                                                             |

Some of the documents that must be signed by our client and us so that the declaration of consent can also be presented in a written format

| Document                                                 | Timing for Creation                         |
| -------------------------------------------------------- | ------------------------------------------- |
| 1. Non-Disclosure Agreement (NDA)                        | After Initial Contract                      |
| 2. Scoping Questionnaire                                 | Before the Pre-Engagement Meeting           |
| 3. Scoping Document                                      | During the Pre-Engagement Meeting           |
| 4. Penetration Testing Proposal (Contract/Scope of Work) | During the Pre-engagement Meeting           |
| 5. Rules of Engagement (RoE)                             | Before the Kickoff Meeting                  |
| 6. Contractors Agreement                                 | Before the kickoff meeting                  |
| 7. Reports                                               | During after the conducted Penetration Test |
|                                                          |                                             |

>[!IMPORTANT] Note
>These documents should be reviewed and adapted by a lawyer after they have been prepared


## Scoping Questionnaire

---

Scoping questionnaire explains the services we are offering and may typically ask the client to choose one or more from the list

- [ ] Internal Vulnerability Assessment
- [ ] Internal Penetration Test
- [ ] Wireless Security Assessment
- [ ] Physical Security Assessment
- [ ] Red Team Assessment
- [ ] External Vulnerability Assessment
- [ ] External Penetration Test
- [ ] Application Security Assessment
- [ ] Social Engineering Assessment
- [ ] Web Application Security Assessment

We should allow the client to be more specific about the required assessment under each of these e.g. Should the Internal Penetration Test be black box? Secure code review?


Some other critical pieces of information include

```
# How many expected live hosts?
# How many IPs/CIDR ranges in scope?
# How many Domains/Subdomains are in scope?
# How many wireless SSIDs in scope?
# How many web/mobile application?
# Do we need to bypass Network Access Control (NAC)
# Will network testing be conducted from an anonymous user on the network or a standard domain user
```

Finally, we will want to ask about information disclosure and evasiveness (if applicable to the assessment type):

- Is the Penetration Test black box (no information provided), grey box (only IP address/CIDR ranges/URLs provided), white box (detailed information provided)
- Would they like to test from a non-evasive, hybrid-evasive (start quiet and gradually become "louder" to access at what level security personnel detect our activities), or fully evasive

---

## Pre-Engagement Meeting

This meeting discusses all relevant components with the customer before the penetration test. Information gathered during this stage and data collected from the scoping questionnaire, will serve as inputs to the Penetration Testing Proposal (Also known as Contract or Scope of Work).

#### Contract - Checklist

| Checkpoint                           | Description                                                                                                                                                                                                                                                                 |     |
| ------------------------------------ | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --- |
| [ ] **NDA**                          | Non-Disclosure Agreement (NDA) refers to a secrecy contract between the client and the contractor regarding all written or verbal information concerning an order/project. The NDA should be signed on or before the kick-off meeting  before any information is disclosed. |     |
| [ ] Goals                            | Milestones that must be achieved during the order/project.                                                                                                                                                                                                                  |     |
| [ ] Scope                            | Individual component to be tested are discussed and defined.                                                                                                                                                                                                                |     |
| [ ] Penetration Testing Type         | We present individual options and explain the benefits. We can also give a recommendation on what we advise.                                                                                                                                                                |     |
| [ ] Time Estimation                  | We need to know the start and end date for the penetration test. This gives us a precise time window to perform the test and helps us plan our procedure                                                                                                                    |     |
| [ ] Third Parties                    | It must be determined which 3rd party providers our customer obtains services. Our client must obtain written consent from these providers describing that they agree and are aware that certain parts of their service                                                     |     |
| [  ] Evasive Testing                 | Evasive testing is the test of evading and passing security traffic and security systems in the customer's infrastruture.                                                                                                                                                   |     |
| [ ] Risks                            | We must also inform our client about the risks involved in the test and the possible consequences. Based on the risks, we can then set the limitations together and take certain precautions.                                                                               |     |
| [ ] Scope Limitations & Restrictions | It's essential to determine which servers, workstations or other  network components are essential for the clients proper functioning and it's customers. We will have to avoid these and must not influence them any further.                                              |     |
| [ ] Information Handling             | HIPAA, PCI, NIST                                                                                                                                                                                                                                                            |     |
| [ ] Contact Information              |                                                                                                                                                                                                                                                                             |     |
| [ ] Lines of communication           |                                                                                                                                                                                                                                                                             |     |
| [ ] Reporting                        | Any customer-specific requirements the report should contain are also discussed.                                                                                                                                                                                            |     |
| [ ] Payment Terms                    | Finally, Prices and the terms of payment are explained                                                                                                                                                                                                                      |     |


Based on the <span style="color:red">Contract Checklist</span> and the input information shared in scoping, the Penetration Testing Proposal (Contract) and Rules of Engagement (RoE) are created.

Rules of Engagement - Checklist

| Checkpoint                                  | Contents                                                                                              |
| ------------------------------------------- | ----------------------------------------------------------------------------------------------------- |
| [ ] Introduction                            | Description of this document.                                                                         |
| [ ] Contractor                              | Company name, contractor full name, job title                                                         |
| [ ] Penetration Testers                     | Company name, pentester full name.                                                                    |
| [ ] Contact Information                     | Mailing addresses, e-mail addresses, and phone numbers of all client parties and penetration testers. |
| [ ] Purpose                                 | Description of the purpose for the conducted penetration test.                                        |
| [ ] Goals                                   | Description of the goals that should achieved with the penetration test.                              |
| [ ] Scope                                   | All IPs, domain names, URLs, or CIDR ranges.                                                          |
| [ ] Lines of Communication                  | Online conferences or phone calls or face-to-face meetings                                            |
| [ ] Time Estimation                         | Start and end dates                                                                                   |
| [ ] Time of the Day to Test                 |                                                                                                       |
| [ ] Penetration Testing Type                | External/Internal Penetration Test/Vulnerability Assessments/Social Engineering                       |
| [ ] Penetration Testing Locations           | Description of how the connection to the client network is established.                               |
| [ ] Methodologies                           | OWASP and others                                                                                      |
| [ ] Objectives / Flags                      | Users, specific files, specific information                                                           |
| [ ] Evidence Handling                       | Encryption, secure protocols                                                                          |
| [ ] System Backups                          | Configuration files, databases and others                                                             |
| [ ] Information handling                    | Strong data encryption                                                                                |
| [ ] Incident Handling and Reporting         | Cases for contact, pentest interruptions, type of reports                                             |
| [ ] Status Meetings                         | Frequency of meetings, dates, times, included parties                                                 |
| [ ] Reporting                               | Type, target readers, focus                                                                           |
| [ ] Retesting                               | Start and end dates                                                                                   |
| [ ] Disclaimers and Limitation of Liability | System damage, data loss                                                                              |
| [ ] Permission to Test                      | Signed contract, contractors agreement                                                                |


#### Contractors Agreement - Checklist for Physical Assessments

If the penetration test also includes physical testing, then an additional contractor's agreement is required

| **Checkpoint**                    |
| --------------------------------- |
| `☐ Introduction`                  |
| `☐ Contractor`                    |
| `☐ Purpose`                       |
| `☐ Goal`                          |
| `☐ Penetration Testers`           |
| `☐ Contact Information`           |
| `☐ Physical Addresses`            |
| `☐ Building Name`                 |
| `☐ Floors`                        |
| `☐ Physical Room Identifications` |
| `☐ Physical Components`           |
| `☐ Timeline`                      |
| `☐ Notarization`                  |
| `☐ Permission to Test`            |

---

## Information Gathering

- Open-Source Intelligence
- Infrastructure Enumeration
- Service Enumeration
- Host Enumeration

## Vulnerability Assessment
We examine and analyze the information gathered during the information gathering phase. The vulnerability assessment phase is an analytical finding based on findings

>[!DEFINITION] Analysis
Analysis is the detailed examination of a process or event, describing it's origin and impact, that with the help of certain precautions and actions, can be triggered to support or prevent future occurrences.
> - Descriptive
> - Diagnostic
> - Predictive
> - Prescriptive


## Vulnerability Research

<span style="color:#9fef00">Information gathering</span> and <span style="color:#9fef00">Vulnerability Research</span> can be considered a part of descriptive analysis. In <span style="color:#9fef00">Vulnerability Research</span> Analysis, we look for already known exploits and security loopholes that have previously been discovered.
- [CVEdetails](https://www.cvedetails.com/)
- Exploit DB
- Vulners
- PacketStormSecurity
- NIST

---

## Exploitation

![[Pasted image 20250711124532.png]]

During this stage, we look for way that these weaknesses can be adapted to our use case to obtain the desired role.

#### Prioritization of Possible Attacks

- Probability of Success
- Complexity
- Probability of Damage

---

## Post-Exploitation

As with the Exploitation stage, we must again consider whether or not to utilize Evasive Testing in the Post-Exploitation stage. This stage includes the following components.
- Evasive Testing
- Information Gathering
- Pillaging
- Vulnerability Assessment
- Privilege Escalation
- Persistence
- Data Exfiltration

#### Evasive Testing

Evasive Testing can be divided into three different categories
- Evasive
- Hybrid-Evasive
- Non-Evasive

#### Information Gathering 

In the Post-Exploitation stage, we go through the Information Gathering and Vulnerability Assessment stages again, which we can consider as parts of the current stage. 
The information gathering stage starts all over again from the local perspective.

#### Pillaging

Pillaging is the stage where we examine the computer host i the corporate network. We analyze the network configurations, 
- Interfaces
- Routing
- DNS
- ARP
- Services
- VPN
- IP Subnets
- Shares
- Network traffic

#### Persistence

Once we have an overview of the system, our immediate next step is maintaining access to the exploited host. This way, if the connection is interrupted, we can still access it.

### Vulnerability Assessment

If we can maintain maintain access and have a good overview of the system,  we can use the information about the system and services running to repeat the Vulnerability Assessment stage but this time from inside the system.

#### Privilege Escalation

In order to move through the entire network without restrictions, we will to get the privileges of the root (Linux-based systems) or the domain administrator/local administrator/SYSTEM (Windows-based)

#### Data Exfiltration

Security systems such as Data Loss Prevention (DLP) and Endpoint Detection and Response (EDR) help  detect and prevent data exfiltration. Some client might want to check whether it is possible to exfiltrate these types of data.

---
## Lateral Movement

---
## Post-Engagement

Once testing is complete, we need ensure we perform the necessary cleanups and also have detailed notes of all our activities.
Our report deliverable should contain the following
-> An attack chain detailing steps taken to achieve compromise
-> A strong executive summary that a non-technical audience can understand
-> Detailed findings specific to client's environment (risk-rating, finding impact, remediation recommendations & high-quality external references related to the issue)
-> Adequate steps to reproduce findings so the team responsible for remediation can understand and test the issue while putting fixes in place.
-> Near, medium and long-term recommendations specific to the environment
-> Appendices which include information such as target scope, OSINT data, password cracking analysis, discovered ports/services, compromised hosts, compromised accounts. files transferred to client-owned systems, any account creation/system modifications, an Active Directory security analysis (if relevant), and any other information necessary to explain a specific finding.

