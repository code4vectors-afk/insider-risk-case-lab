# Speak the Language: Insider Risk & Investigations Glossary

**Version 0.1 · December 2026**
**Prepared by Christian Silva**

This is a working glossary for the case lab. It translates the plain-English phrases I use when I am thinking out loud into the terms investigators, lawyers, security leaders and hiring managers use. It also keeps me honest about what a term does and does not mean.

**Built from:** Case 001, *Tesla, Inc. v. Khatilov* (2021); Case 002, *United States v. Levandowski* (2020).

---

## 1. Quick swap: what I say vs. what the industry says

| What I say | What to say in an interview or memo | Why it matters / caution |
|---|---|---|
| "Canary files" | **Honeytokens** or **canary documents** | "Canary document" is a type of honeytoken. "Canary trap" is the technique of giving different versions of a document to different people to identify a leak. |
| "Marked documents" | **Uniquely marked, watermarked, or fingerprinted documents** | Each copy has a unique identifier so the source of a leak can be traced. Say "watermarked" or "fingerprinted," not "marked." |
| "Don't poison the data" | **Preserve evidence integrity; avoid contamination or spoliation** | Do not say "data poisoning." That means corrupting data or an AI model on purpose. You mean do not alter the original evidence. |
| "Let it ride" | **Enhanced monitoring with deferred confrontation**, under written legal authorization | There is no single standard term. Say exactly what it is: you are monitoring longer, with a deadline and stop conditions, before you interview the subject. |
| "Tip him off" | **Alert the subject** or **compromise the investigation** | "Tipping off" is also a legal term in money-laundering law. Avoid confusion. |
| "Special software and files" | **Lawfully approved monitoring tools: DLP, CASB, EDR, UEBA, honeytokens** | Keep it specific and legal. Never imply malware, unauthorized access, or planting evidence. |
| "Benefactor" | **Beneficiary** or **external recipient** | A benefactor is a donor. The person or entity receiving stolen data is a beneficiary. Use **possible co-conspirator** only if the evidence supports an agreement. |
| "Other employees helping him" | **Witting insiders, collusive insiders, or possible co-conspirators** | "Accomplice" is a criminal-law term. Use "possible" until the evidence supports more. |
| "IP theft" | **Trade secret misappropriation** (civil) or **theft of trade secrets** (criminal, 18 U.S.C. § 1832) | "Economic espionage" (18 U.S.C. § 1831) is the narrower criminal offense involving intent to benefit a foreign government. |
| "It's a crime" | **Potential criminal conduct** before charging; **alleged** in a civil complaint | In public writing, say "potential" and "alleged." Precision protects you and the case. |
| "He deleted it" | **Evidence destruction, anti-forensics, or spoliation** | "Spoliation" is the legal term for destroying or altering evidence relevant to litigation. "Anti-forensics" implies intentional evasion. Do not use it without support. |
| "Full visibility" | **End-to-end visibility; data-flow and network mapping; attribution** | Say what you can actually see: egress, destination, recipient, other participants. |
| "Let's preserve the laptop" | **Forensic imaging and chain of custody** | An image is a bit-for-bit copy, preferably verified by hash. A screenshot or copied folder is not the same thing. |
| "Screen-share interview" | **Remote subject interview** | Do not confuse an interview with a **remote forensic collection**. One produces statements; the other preserves evidence. |
| "Get law enforcement" | **Criminal referral** or **cross-report to law enforcement** | In a public agency, this may also mean notifying the public corruption unit or a task force. |
| "Beneficiary is a co-conspirator" | **Beneficiary, or possible co-conspirator** | Federal conspiracy requires an agreement plus an overt act. Test that theory; do not assume it. |
| "Counterintelligence case" | **Possible counterintelligence dimension** or **foreign intelligence nexus** | Use "counterintelligence inquiry" only when there are facts pointing to a foreign intelligence service or foreign beneficiary. Keep the word "possible" until then. |

---

## 2. Three sentences that sound like the language

Use these when you need to explain the posture out loud:

> "I would treat this as a potential criminal trade secret case and open a criminal referral track, while running quiet preservation and enhanced monitoring under written legal authorization."

> "I would use legally approved canary documents or honeytokens to trace movement without altering the original evidence or creating a chain-of-custody problem."

> "I would not confront the subject yet. I would keep the investigation covert, map the destination and any possible co-conspirators, and only interview after the evidence is preserved and law enforcement and counsel agree on timing."

---

## 3. Glossary by domain

### A. Investigation framing and legal

| Term | What it means | How I use it |
|---|---|---|
| **Insider risk** | The broader program area: risk created by people who have legitimate access to an organization's systems, data, facilities or people. | "This is an insider risk matter that needs to be triaged as potential criminal conduct." |
| **Insider threat** | A person or event that can cause harm from inside the organization. Often used for malicious, negligent or unwitting insiders. | "Malicious insider" when the evidence supports intent; "negligent insider" when it does not. |
| **Witting insider** | An employee or contractor who knowingly participates in the misconduct. | "We need to rule out a witting insider who helped him move the files." |
| **Unwitting insider** | Someone used by another person without knowing the full purpose. | "A recruiter or vendor could be an unwitting insider." |
| **Negligent insider** | Someone whose carelessness creates risk, without intent. | "Not every policy failure is a malicious insider." |
| **Administrative investigation** | An internal investigation into a policy, conduct or employment issue. It may lead to discipline, termination or process changes. | Do not confuse this with a criminal investigation. Run both tracks separately. |
| **Criminal investigation** | An investigation into conduct that may violate criminal law, carried out by or with law enforcement and prosecutors. | "Treat it as a potential criminal investigation until the facts say otherwise." |
| **Preliminary inquiry** | A short, documented first look to decide whether a full investigation is warranted. | "We need a preliminary inquiry before we decide whether to open a subject file." |
| **Criminal referral** | Sending facts to a law enforcement agency or prosecutor for criminal review. | "Make the criminal referral early so Evidence can be preserved through legal process." |
| **Cross-reporting** | Reporting the same incident to another agency or oversight body. | "Cross-report to the public corruption unit." |
| **Counterintelligence (CI) inquiry** | An inquiry into whether foreign intelligence or a foreign beneficiary is involved. | "Run a counterintelligence check before assuming this is only a domestic IP case." |
| **Foreign intelligence entity (FIE)** | A foreign government or non-state actor that conducts intelligence activity. | "If there is a foreign entity in the chain, the FBI or a CI partner should be at the table." |
| **Economic espionage** | 18 U.S.C. § 1831. Stealing a trade secret intending to benefit a foreign government, foreign instrumentality or foreign agent. | "This becomes economic espionage only if the evidence supports a foreign government benefit." |
| **Theft of trade secrets** | 18 U.S.C. § 1832. Stealing or attempting to steal a trade secret to benefit someone other than the owner, intending or knowing the offense will injure the owner. | This is the charge Levandowski pleaded guilty to. |
| **Parallel proceedings** | A civil case and a criminal case running at the same time, with separate rules and burdens of proof. | "We have to manage the civil and criminal tracks separately and avoid looking like we are using the civil case to help the government." |
| **Conspiracy** | Federal conspiracy requires an agreement between two or more people to commit a crime and an overt act in furtherance. State rules vary. | "Beneficiary and possible co-conspirator are different findings." |

### B. Data, theft and destination

| Term | What it means | How I use it |
|---|---|---|
| **Intellectual property (IP)** | Legal rights in creations: trade secrets, patents, copyrights, trademarks. | In an insider case, say exactly which type of IP is involved. |
| **Trade secret** | Information the owner has taken reasonable measures to keep secret, that is not generally known, and that has independent economic value from being secret. | "The Chauffeur Weekly Update qualified as a trade secret because Google took steps to protect it and it had competitive value." |
| **Proprietary information** | Business information owned or controlled by the company. Broader than "trade secret." | "The policy gives the company contractual protection over proprietary information, not just legal trade secrets." |
| **Confidential information** | Information restricted by policy, contract or law. | "Confidential is the policy contract category; trade secret is the legal category." |
| **Misappropriation** | Improper acquisition, disclosure or use of a trade secret. | "Civil trade secret misappropriation" is the right phrase for a lawsuit. |
| **Collection** | Gathering data, often before it is moved. | "He collected files from two repositories over several weeks." |
| **Staging** | Putting data in one place before sending it out. | "Staging is the step between access and exfiltration." |
| **Exfiltration** | Unauthorized transfer of data out of the organization. | "Exfiltration to personal cloud storage." |
| **Egress** | Outbound network traffic. | "Monitor egress, not just downloads." |
| **Aggregation** | Combining separate files or records to create a more sensitive picture. | "Even individually public files can become a trade secret when aggregated." |
| **Removable media** | USB drives, external hard drives, phones and other portable storage. | "Block or log removable media on corporate devices." |
| **Shadow IT** | Technology used without IT or security approval. | "Personal Dropbox is classic shadow IT." |
| **Personal cloud storage** | Consumer file-sharing services such as Dropbox, Google Drive, Box or OneDrive used for work data. | "Alert on uploads to personal cloud storage." |
| **Destination** | Where the data went: a personal account, competitor, foreign entity or unknown recipient. | "Map the destination before you confront him." |
| **External recipient** | The person or entity receiving the data. | Use "beneficiary or possible co-conspirator" until you prove the relationship. |
| **Beneficiary** | The person or entity that benefits from the theft. | "Who is the beneficiary of the information?" |
| **Attribution** | Identifying who is behind an account, device or activity. | "We need attribution before we call the recipient a co-conspirator." |

### C. Detection and controls

| Term | What it means | How I use it |
|---|---|---|
| **DLP (Data Loss Prevention)** | Tools and rules that detect or block sensitive data leaving a system. | "DLP should have flagged the 14,000-file transfer or the Dropbox upload." |
| **CASB (Cloud Access Security Broker)** | A control point between users and cloud services that sees cloud usage and can block or log uploads. | "CASB gives visibility into sanctioned and unsanctioned cloud apps." |
| **UEBA (User and Entity Behavior Analytics)** | Behavioral analytics that baseline normal activity and flag anomalies. | "A UEBA rule should flag a first-time repository access by a senior manager." |
| **SIEM (Security Information and Event Management)** | A platform that collects and correlates security logs and alerts. | "The SIEM alert is the start of the investigation, not the end." |
| **EDR (Endpoint Detection and Response)** | Endpoint monitoring and response tools on laptops and servers. | "EDR helps detect data staging and transfer on the laptop." |
| **SOC (Security Operations Center)** | The team that monitors alerts and runs incident response. | "SOC triages the alert and opens a case file." |
| **Least privilege** | Giving each user the minimum access needed to do their job. | "Access is role-based and reviewed; a new hire does not inherit another team's repository." |
| **Need-to-know** | Access is limited to people who need the information for a specific task. | "Repository-level need-to-know would have kept the EHS hire out of the WARP Drive scripts." |
| **RBAC (Role-Based Access Control)** | Access granted by role, not by individual exception history. | "RBAC and access recertification reduce inherited access." |
| **Separation of duties** | Splitting tasks so one person cannot move data alone without a check. | "Use separation of duties for high-value repositories." |
| **Access review / recertification** | Periodic review of who still needs access, especially after role changes and departures. | "Make access review part of onboarding and offboarding." |
| **Offboarding** | The controlled process for departing employees: revoke access, recover devices, confirm data return, preserve logs. | "Offboarding is a control, not just an HR checklist." |
| **Honeytoken** | A fake or decoy data element placed in a system so any access or use triggers an alert. | "A canary document is a document-based honeytoken." |
| **Canary document** | A decoy or uniquely marked document used to detect access or trace a leak. | Use with Legal approval and chain-of-custody planning. |
| **Canary trap** | Giving different versions of a document to different people, each with a unique change, to identify the leaker. | "A canary trap can identify a leak channel, but it needs careful controls." |
| **Watermarking / fingerprinting** | Adding unique, ideally invisible, identifiers to each copy of a document to trace its source. | "Fingerprinted documents" is the professional phrasing. |

### D. Forensics, evidence and e-discovery

| Term | What it means | How I use it |
|---|---|---|
| **DFIR (Digital Forensics and Incident Response)** | The discipline that investigates and responds to digital incidents. | "Bring in DFIR before you touch the laptop." |
| **Forensic image** | A bit-for-bit copy of a device or storage media, usually hashed to prove integrity. | "We need a forensic image with a hash before analysis." |
| **Remote collection** | Acquiring data from a device over a network rather than physically taking the device. | "Remote collection is not the same as taking custody of the laptop." |
| **Chain of custody** | A documented record of who handled evidence, when, and how. | "No chain of custody means a weak exhibit." |
| **Evidence integrity** | The state of evidence being unaltered and trustworthy. | "Preserve evidence integrity before the interview." |
| **Contamination** | Adding, changing or losing data in a way that undermines its reliability. | "Do not contaminate the evidence with an unreviewed tool." |
| **Legal hold / litigation hold** | A directive to preserve potentially relevant evidence once litigation or an investigation is reasonably anticipated. | "Issue a legal hold before the employee is terminated." |
| **Preservation letter** | A written demand to preserve evidence, often sent to a third party. | "Send a preservation letter to the cloud provider through counsel." |
| **Spoliation** | Destruction, alteration or failure to preserve evidence relevant to litigation. | "Deleting the Dropbox app during the interview is potential spoliation." |
| **Anti-forensics** | Techniques used to hide or destroy evidence, such as wiping, timestomping or encrypted containers. | "Call it anti-forensics only when you have evidence of intent." |
| **Timeline analysis** | Building a complete chronology from logs and device artifacts. | "The timeline shows access after he left the company." |
| **Triage** | A quick first pass to decide what needs full collection or analysis. | "Do not let triage overwrite the original." |
| **EDRM** | Electronic Discovery Reference Model; a common framework for handling e-discovery stages. | "We use an EDRM-style workflow for collection and review." |

### E. Monitoring, containment and response

| Term | What it means | How I use it |
|---|---|---|
| **Containment** | Limiting the damage and stopping further loss without destroying evidence. | "Contain access quietly if you can; contain openly if the harm is imminent." |
| **Isolation** | Separating a device or account from the network or other systems. | "Isolate the laptop before imaging it." |
| **Access revocation** | Removing a person's account or permissions. | "Revoke access at the right moment, not as a warning shot." |
| **Enhanced monitoring** | Watching an account, device or data set more closely than normal. | "Enhanced monitoring under a written decision, with stop conditions." |
| **Deferred confrontation** | The decision not to interview or accuse the subject until evidence is preserved and the network is mapped. | "Deferred confrontation is a strategy, not hesitation." |
| **Covert containment** | Reducing risk without alerting the subject. | "Covert containment buys time; it is not a substitute for evidence preservation." |
| **Stop conditions** | Pre-agreed triggers that require the team to end monitoring and move to immediate containment or action. | "Write the stop conditions: imminent harm, loss of visibility, risk to evidence, law enforcement direction." |
| **Authorization lane** | My shorthand for the written approvals, scope, deadline, review date and legal sign-off required before a sensitive monitoring decision. | "Do not let it ride without an authorization lane." |

### F. Interviews and public-sector rights

| Term | What it means | How I use it |
|---|---|---|
| **Subject interview** | A planned interview of a person believed to have engaged in misconduct. | "Treat him as a subject, not a witness." |
| **Witness interview** | An interview of someone with relevant information who is not a suspect. | "Start with witnesses who are not the subject." |
| **Administrative interview** | An interview about policy or employment conduct, not a criminal case. | "Do not run a criminal subject interview as an administrative chat." |
| **Non-custodial interview** | An interview where the person is free to leave and not under arrest. | "Document that it was non-custodial." |
| **Miranda warning** | The requirement that government agents advise a person of rights before custodial interrogation. Private employers are not generally the government. | "Do not promise a private employee Miranda; do not falsely imprison them either." |
| **Garrity protection** | Public-employee protection against use of compelled statements in a criminal prosecution. | "If you compel the officer's statement, Garrity applies." |
| **Loudermill** | Public-employee due-process right to notice and an opportunity to respond before a deprivation of a property interest in employment. | "Before termination, check the Loudermill process." |
| **Weingarten** | Union-represented employee's right to union representation in an investigatory interview that may lead to discipline. | "Offer representation if the employee is in a bargaining unit." |
| **Fla. Stat. 112** | Florida Officers' Bill of Rights, giving covered officers procedural rights in investigations. | "Preserve the officer's Statute 112 rights and the agency procedure." |
| **Public corruption unit** | A law-enforcement or prosecutor unit that handles criminal misconduct by public officials or employees. | "If the allegation is criminal, notify the public corruption unit immediately." |
| **Modified duty** | Temporary change in duties (for example, off the road and no firearm) while an administrative investigation runs. | "High-liability administrative case? Modify duty and connect the officer to EAP or peer support." |
| **EAP** | Employee Assistance Program; confidential counseling and support. | "Offer EAP, peer support or the police psychologist." |

### G. Legal process and outcomes

| Term | What it means | How I use it |
|---|---|---|
| **Subpoena** | A legal demand for documents, testimony or records, often from a third party. | "We need a subpoena or preservation request to the cloud provider through counsel." |
| **Search warrant** | A court order authorizing law enforcement to search and seize property. | "A private employer cannot get a search warrant; law enforcement can." |
| **TRO (temporary restraining order)** | A short-term court order, often issued quickly, to preserve the status quo. | "Tesla obtained a TRO on the day it filed." |
| **Preliminary injunction** | A court order after a hearing that maintains the status quo while the case proceeds. | "The preliminary injunction restricted disclosure and required preservation." |
| **Permanent injunction** | A final court order prohibiting or requiring certain conduct. | "The settlement included a three-year permanent injunction." |
| **Stipulated injunction** | An injunction agreed to by the parties rather than imposed after a full trial. | "The parties filed a stipulated permanent injunction." |
| **Indictment** | A formal felony charge issued by a grand jury. | "Levandowski was indicted on 33 counts." |
| **Information** | A formal criminal charge filed by prosecutors, typically with the defendant's waiver of indictment. | Do not use "information" for "intelligence." Context matters. |
| **Plea agreement** | The negotiated agreement in which a defendant pleads guilty, usually to fewer counts, with agreed facts and sentencing terms. | "He pleaded guilty to one count; the other 32 were dismissed." |
| **Factual basis** | The admitted facts that support a guilty plea. | "The factual basis admits he intended to benefit himself and Uber." |
| **Restitution** | Money the defendant is ordered to pay to a victim for losses. | "He was ordered to pay $756,499.22 in restitution to Waymo." |
| **Supervised release** | A period of court supervision after prison. | "He received three years of supervised release." |
| **Forfeiture** | The government taking property connected to a crime. | "Forfeiture can be part of a plea or sentence." |
| **Pardon** | Executive clemency that relieves punishment; it does not erase the admitted facts or the historical record. | "He was pardoned in January 2021; the conviction and the facts remain part of the record." |

---

## 4. Words to avoid (or use carefully)

| Avoid | Why | Say instead |
|---|---|---|
| **Data poisoning** | In security and AI, this means corrupting data or a model on purpose. It is not what you mean by "don't contaminate evidence." | "Preserve evidence integrity; avoid contamination or spoliation." |
| **Benefactor** | A benefactor gives money or help. It can mean the opposite of a theft beneficiary. | "Beneficiary" or "external recipient." |
| **Tipping off** | In money-laundering and sanctions law, this is a specific offense. | "Alerting the subject" or "compromising the investigation." |
| **Hacker** for an insider | It implies external intrusion and can confuse the legal theory. | "Malicious insider" or "internal threat actor." |
| **Spy** or **counterintelligence** without a foreign nexus | Counterintelligence is about foreign intelligence threats, not ordinary IP theft. | "Possible counterintelligence dimension" if facts point that way; otherwise "trade secret theft." |
| **Stolen** in a civil complaint before adjudication | In civil pleadings, allegations are not proof. | "Alleged misappropriation" or "allegedly taken." |
| **Forensic wipe** | It implies a specific, intentional destruction method that may not be proven. | "Deleted," "wiped," or "anti-forensics" only with evidence of intent. |
| **Weaponized** | Sounds dramatic and can suggest intent you have not proven. | "Used to exfiltrate data" or "facilitated the transfer." |

---

## 5. Standards and frameworks to cite accurately

Do not throw these around unless you know what they cover. Each one gives you a credible anchor for a control or process you are already describing.

| Framework or standard | What it covers | How to use it |
|---|---|---|
| **NIST SP 800-61** | Incident response lifecycle: preparation, detection, containment, eradication, recovery, lessons learned. | "We follow an incident-response lifecycle with preservation before confrontation." |
| **NIST SP 800-53** | Security and privacy controls for federal systems and a widely used control catalog. | "Map access reviews, least privilege and audit logging to control families." |
| **NIST SP 800-88** | Media sanitization and disposal. | Cite when discussing device wiping, reuse or disposal, not for legal holds. |
| **ISO/IEC 27001 and 27002** | Information security management systems and controls. | "Align the insider risk program with an ISMS and access controls." |
| **SEI CERT insider threat guidance** | Research-based insider threat program practices and risk indicators. | "Use CERT's insider threat typology: malicious, negligent and unintentional." |
| **CISA Insider Threat Mitigation Guide** | Practical guidance for insider threat programs, especially in critical infrastructure and government. | "Use CISA's program elements for employee awareness, reporting and monitoring." |
| **EDRM** | Electronic discovery lifecycle and best practices. | "Preserve, collect, review and produce with an EDRM-style process." |
| **ACFE Fraud Examiners Manual** | Fraud examination methods, interviewing and evidence standards. | Cite for fraud investigation methodology, not for digital forensics alone. |
| **The Sedona Conference** | Legal holds, proportionality and e-discovery commentary. | Cite for legal hold and preservation discussions. |
| **18 U.S.C. §§ 1831, 1832, 1839** | Federal economic espionage, trade secret theft and definitions. | Cite when distinguishing civil misappropriation from federal crimes. |

---

## 6. How to use this in an interview

- **Speak in nouns and standards, not adjectives.** "I would run a criminal referral track and a separate administrative track" sounds better than "I would go after him hard."
- **Name what you can see.** "Egress, endpoint, cloud audit and destination" is stronger than "full visibility."
- **Keep the legal line clean.** Use "alleged," "potential," "possible co-conspirator" and "subject" until the facts support more.
- **Say what you would not do.** "I would not let the subject control the screen share" or "I would not conduct the interview before preservation" shows judgment more than listing tools.
- **Cite a framework only when it fits.** One accurate reference is better than five name-drops.

---

*This glossary is a living document. Add terms as cases come in; correct definitions when the law or practice requires it. Definitions are plain-language summaries, not legal advice.*
