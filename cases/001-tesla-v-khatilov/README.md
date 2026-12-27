# Case 001: Tesla, Inc. v. Khatilov (2021)

**Contain First, Interview Later**
*A public-source reconstruction of a rapid insider theft and the cost of early confrontation*

**Prepared by:** Christian Silva
**Date:** December 2026
**Format:** [PDF case study](case-study.pdf) · [HTML case study](case-study.html)

> **Key finding.** Tesla's complaint describes a fast exfiltration and a costly investigative sequence: the company detected an unauthorized download of about 26,000 files on January 6, 2021, and interviewed the employee that same day while he still controlled the laptop and the personal Dropbox account. By the end of the interview, evidence had been deleted in front of the investigators. The lesson is not that Tesla failed to notice. The lesson is that it confronted a potential criminal investigation as an administrative interview, before it contained the data and found out where the information was going.

**Important.** These facts come from Tesla's complaint and the parties' stipulated dismissal. The allegations were not proven at trial. A settlement is not an admission of liability. Sections marked as analysis are my professional judgment, not findings of fact.

---

## 1. Case at a glance

| Item | What the public record shows |
|---|---|
| Dispute | *Tesla, Inc. v. Alex Khatilov*, No. 4:21-cv-00528-YGR (N.D. Cal.) |
| Actor | Newly hired Senior Software Quality Assurance Engineer, responsible for environmental, health and safety automation scripts. |
| Data | Tesla alleged proprietary quality-assurance automation scripts for its WARP Drive system, roughly 200 man-years of work over twelve years, written in Python. |
| Access | Scripts were limited to about 40 quality-assurance engineers out of roughly 50,000 employees; only eight people could grant access. The new hire could reach files unrelated to his assigned EHS system. |
| Signal | Tesla's information security team detected the download of up to approximately 26,000 files on January 6, 2021, through monitoring software. |
| Response | Same-day Microsoft Teams interview while the employee worked remotely. He delayed screen sharing, deleted the Dropbox desktop application, and later claimed he had "forgot" the files. He was terminated that day. |
| Outcome | Tesla sued on January 22, 2021, obtained a temporary restraining order that day and a preliminary injunction on February 3. The parties settled in August 2021 for a confidential payment, a three-year permanent injunction and audit rights. |

**Unknown from the public docket reviewed:** the monitoring product and rule logic, the internal interview plan, whether the device or account was preserved before the interview, and whether law enforcement was contacted.

## 2. Timeline

- **Dec 28, 2020:** Hired as Senior Software QA Engineer, assigned to EHS automation scripts.
- **Dec 31, 2020:** Allegedly begins downloading thousands of files and transferring them to a personal Dropbox account.
- **Jan 4, 2021:** Bulk download activity completed; additional files downloaded January 6.
- **Jan 6, 2021:** Information security detects up to about 26,000 files and concludes the transfer was unauthorized.
- **Jan 6, 2021:** Same-day remote interview. He claims only personal documents, delays screen share for over a minute while deleting, then admits thousands of files and says he "forgot." Terminated that day.
- **Jan 22, 2021:** Tesla files suit; court enters temporary restraining order.
- **Feb 3, 2021:** Preliminary injunction entered.
- **Aug 25, 2021:** Parties file stipulated dismissal and proposed permanent injunction.
- **Aug 30, 2021:** Court grants dismissal and permanent injunction: confidential payment, three-year injunction and audit rights.

## 3. The decision I would change

| What the complaint describes | What I would do instead |
|---|---|
| Same-day interview while the subject was remote and still controlled the laptop. | **Contain quietly.** Preserve logs, endpoint, email, chat and cloud audit data before anyone knows they are a suspect. |
| Investigators could only watch the screen; they could not control the mouse, keyboard or Dropbox account. | **Treat it as criminal.** Potential intellectual property theft, not a policy conversation. Open a criminal-intelligence track and brief law enforcement partners. |
| The subject deleted the Dropbox client and local information during the call. | **Find the destination and the network.** Who is receiving the data? Is anyone inside the company assisting? Are there physical, foreign or counterintelligence dimensions? Treat the recipient as a beneficiary or possible co-conspirator until the evidence proves otherwise. |
| Tesla admitted it could not confirm whether he took more files, shared them or moved them elsewhere. | **Buy time and visibility.** Let the activity run only under written legal review and a deadline, and only when monitoring can capture the destination. |
| The case stayed civil. A confidential settlement, not a finding of fact, closed it. | **Confront once, at the end.** After evidence is preserved and the network is mapped, coordinate the interview and takedown with legal and law enforcement. |

> At the outset, this is not just an administrative issue. This is a crime. There is no reason to call him out and confront him while the evidence is still on a device and an account he controls.

## 4. My investigative posture: potential criminal case

When I first look at this file, I do not treat it as an HR problem. It is a potential criminal investigation with a possible counterintelligence dimension until the facts show otherwise. The immediate question is not "what does he say?" It is "where is the information going, and who else is helping him?"

| Question | What I would run down |
|---|---|
| **Destination** | Personal cloud and email accounts, foreign or competitor domains, encrypted channels, external contacts, where files were viewed or shared after upload. |
| **Network** | Other employees, contractors, vendors, friends or family involved; anyone with access to the same account; who received files or helped cover tracks. |
| **Pattern** | New-hire timing, access outside the assigned role, volume, off-hours activity, new devices, sync clients, portable media, travel, physical meetings and badge access. |
| **Counterintelligence** | Any indication of a foreign government, foreign company or proxy beneficiary; the nature of the data; whether the theft is IP, client data or security architecture. |
| **Containment** | What can be frozen or monitored without alerting the subject; what cannot wait because the harm is imminent and irreversible. |

### The "let it ride" decision

Letting the activity continue is a contained surveillance decision, not indecision. The subject is not tipped off while the team maps the destination and network. But the decision needs a leash. If the activity shows imminent irrecoverable harm, if monitoring cannot actually see where the data is going, or if the evidence plan is at risk, the decision flips to immediate containment even if that tips the subject.

**The authorization lane.** Before the team lets activity continue, the decision needs legal approval, a defined monitoring scope, a named decision-maker, a realistic ability to observe the destination, success criteria, a hard deadline and a review date, and written stop conditions: imminent irrecoverable harm, loss of visibility, risk to evidence preservation, or law enforcement direction. Without those, "let it ride" is hope, not a strategy.

**Beneficiary is not automatically a co-conspirator.** The investigation should test whether an external recipient is an innocent receiver, a beneficiary, or a co-conspirator with an agreement. Call them a beneficiary or possible co-conspirator until the evidence supports more. The same discipline applies to other employees: look for assistance, do not assume it.

**Canary files and special data.** One option is to place legally approved canary documents or unique markers in the data set so movement can be traced without contaminating the evidentiary record. This must be approved by Legal, documented, and handled so it does not alter original evidence, plant evidence, entrap or affect innocent users. Special software must stay inside lawful monitoring and evidence-handling rules. This is not legal advice.

## 5. What the record says about the controls

| Layer | What existed or was alleged | Gap |
|---|---|---|
| Access | About 40 QA engineers had access; only eight could grant it. | A new hire on a separate EHS system could reach the WARP Drive script repository. Team-level access was broader than need-to-know. |
| Policy | NDA and Internet Usage Policy prohibited unauthorized copying and personal cloud storage. | The policy did not stop installation of Dropbox or the upload. |
| Detection | Monitoring software detected about 26,000 files on January 6. | Detection came after several days of exfiltration. The complaint does not disclose the rule or whether destination was monitored. |
| Egress | No disclosed block on consumer cloud sync. | Unsanctioned personal cloud storage on a corporate laptop was an open channel. |
| Behavior | No disclosed new-hire anomaly alert. | A three-day-old employee downloading thousands of files outside his system did not trigger a stop. |
| Response | Same-day interview, termination, civil suit, injunction. | Confronted the subject before isolating the device or preserving the external account. Evidence was deleted during the interview. |

**Controls I would prioritize**

- **Access minimization:** new-hire and role-change access reviews; repository-level need-to-know; remove inherited access that does not match the job.
- **Egress control:** block or require approval for personal cloud-sync clients on corporate devices; alert on unsanctioned cloud destinations.
- **DLP / CASB:** inspect uploads, not just downloads; flag sensitive repository names, volume and destination.
- **UEBA:** baseline each role; alert on new-hire bulk access, access outside assigned systems, and off-hours transfers.
- **Evidence preservation:** a tested remote-isolation and forensic-collection playbook for remote employees. Never let a subject drive a screen share during an interview.

## 6. Why the interview can wait

An early interview only makes sense when it buys something that preservation cannot: the location of a missing person, an imminent threat, a victim at risk, or a co-conspirator who will otherwise disappear. In an IP theft case, an interview mostly gives the subject a warning and a chance to delete. The interview is the end of the investigation, not the beginning.

**What a disciplined endgame looks like**

1. **Evidence preserved:** device image, cloud and email logs, network logs, physical access, anything the monitoring captured.
2. **Network mapped:** destination account, external beneficiaries, possible internal accomplices, physical or foreign contacts.
3. **Legal and law enforcement aligned:** counsel and partners decide timing, seizure, referral and civil remedies.
4. **Subject classified correctly:** a subject, not a witness. The interview plan assumes minimization and possible destruction.
5. **Interview conducted with control:** devices secured, no screen-share control by the subject, HR and counsel present, questions documented, no promises or threats.
6. **Action:** terminate, disable access, preserve privileges, refer for criminal review, seek immediate injunctive relief if needed.

**Five questions for the end, not the start**

1. Walk me through how you use personal cloud storage on your work laptop and what you have uploaded.
2. What Tesla files have you copied, downloaded or sent to any personal account or device?
3. What business reason did you have for each transfer?
4. Who else has access to those accounts or copies of those files?
5. What other devices, accounts, people or locations should we know about?

**Public-sector parallel**

When the employee is a sworn officer, the same contain-first logic still applies, with a different rights framework. Florida Statute 112 rights and the agency's procedure must be preserved. The officer may be a witness, a subject or an administrative suspect from the start, and the line of questioning changes accordingly. If criminal exposure exists, the public corruption unit is notified immediately. If the issue is administrative and high-liability, such as excessive force or drinking on duty, the agency intervenes at once: bring the officer in, assess, connect them with EAP, peer support or the police psychologist, and modify duty so they are off the road and not carrying a firearm while the case proceeds. You can protect the agency, the public and the employee at the same time if you follow the procedure.

## 7. The 24-hour checklist I would bring to a new case

- Open it as a potential criminal investigation, not an HR matter.
- Preserve first: legal hold, logs, email, chat, cloud audit, endpoint, physical access and CCTV if relevant.
- Contain quietly where possible. Do not interview, do not warn, do not disable anything that tips the subject unless harm is imminent.
- Brief Legal, HR and the appropriate law enforcement partner. Decide the referral path early.
- Map the data, the destination, the beneficiary or possible co-conspirator, and anyone inside or outside the company who may be assisting.
- Check the physical dimension: badge access, meetings, travel, devices, packages, relationships.
- Write the "let it ride" decision: justification, legal approval, monitoring scope, evidence plan, review date and stop conditions.
- Plan the endgame before acting: preservation, isolation, interview, termination and injunctive relief.

## 8. Limits of this analysis

- **Allegations only:** the company's complaint is one side of the case. The record reviewed does not include a trial verdict or finding of fact.
- **Settlement is not proof:** the August 2021 settlement is not an admission of liability.
- **Simulated judgment:** my recommendations are a professional reconstruction, not a claim about what Tesla's team actually did or why.
- **Unknowns:** the monitoring product and rules, whether the device or account was preserved before the interview, whether law enforcement was contacted, and the full contents or destination of the Dropbox account.

## Sources

1. *Tesla, Inc. v. Khatilov*, No. 4:21-cv-00528-YGR (N.D. Cal.), Complaint, Dkt. 1 (filed Jan. 22, 2021). [CourtListener PDF](https://storage.courtlistener.com/recap/gov.uscourts.cand.372304/gov.uscourts.cand.372304.1.0_1.pdf)
2. *Tesla, Inc. v. Khatilov*, Joint Stipulation of Dismissal and Proposed Stipulated Permanent Injunction, Dkt. 33 (filed Aug. 25, 2021). [CourtListener PDF](https://storage.courtlistener.com/recap/gov.uscourts.cand.372304/gov.uscourts.cand.372304.33.0.pdf)
3. CourtListener docket, *Tesla, Inc. v. Khatilov*, No. 4:21-cv-00528 (N.D. Cal.). [Docket](https://www.courtlistener.com/docket/36968980/tesla-inc-v-khatilov/)
4. Docket order granting dismissal and permanent injunction, Dkt. 34 (Aug. 30, 2021).

---

*Public-source case study prepared by Christian Silva. No confidential, proprietary, BSO, CJIS or law-enforcement records were used. This is investigative analysis, not legal advice. All allegations remain allegations; the reconstruction and judgment sections are explicitly labeled as analysis.*
