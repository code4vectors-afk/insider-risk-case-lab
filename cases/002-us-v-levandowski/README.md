# Case 002: United States v. Anthony Scott Levandowski (2020)

**Status:** Case selection and reconstruction brief
**Prepared:** 2026-12-26
**Public record:** Plea agreement, DOJ sentencing release, sentencing memorandum, and public reporting on the pardon
**Why this case next:** It is the criminal counterpart to Tesla. Different pattern (pre-departure executive theft, not a new hire), different data (source repository and strategy documents), and a full legal arc: investigation, indictment, guilty plea, sentencing, and pardon.

**Labels:** **[DISCLOSED]** in the public record. **[INFERRED]** reasoned deduction. **[SIMULATED]** professional reconstruction of likely methods or decisions not disclosed. **[UNKNOWN]** not determinable from the public sources reviewed.

## Sources

1. Plea Agreement, *United States v. Levandowski*, No. 3:19-cr-00377-WHA (N.D. Cal.), Dkt. 77-1 (filed Mar. 19, 2020). https://storage.courtlistener.com/recap/gov.uscourts.cand.346583/gov.uscourts.cand.346583.77.1.pdf
2. U.S. Department of Justice, U.S. Attorney's Office, N.D. Cal., "Former Uber Executive Sentenced To 18 Months In Jail For Trade Secret Theft From Google" (Aug. 4, 2020). https://www.justice.gov/usao-ndca/pr/former-uber-executive-sentenced-18-months-jail-trade-secret-theft-google
3. United States' Sentencing Memorandum, *United States v. Levandowski*, No. 3:19-cr-00377-WHA. https://digitalcommons.law.scu.edu/cgi/viewcontent.cgi?article=3289&context=historical
4. Kirsten Korosec, "Former Google engineer Anthony Levandowski among list of last-minute Trump pardons," TechCrunch (Jan. 19, 2021). https://techcrunch.com/2021/01/19/former-google-engineer-anthony-levandowski-among-list-of-last-minute-trump-pardons/
5. David Shepardson, "Trump pardons former Google self-driving car engineer Levandowski," Reuters (Jan. 20, 2021). https://www.reuters.com/article/world/us/trump-pardons-former-google-self-driving-car-engineer-levandowski-idUSKBN29P0JM/

## 1. Case snapshot

- **Case:** *United States v. Anthony Scott Levandowski*, No. 3:19-cr-00377-WHA (N.D. Cal.).
- **Actor:** A senior Google engineer who co-founded Google's self-driving car program, Project Chauffeur, and later founded a competing startup, Ottomotto. [DISCLOSED]
- **Charge:** One count of theft and attempted theft of trade secrets, 18 U.S.C. § 1832, after pleading guilty to Count 33 of a 33-count indictment. The remaining 32 counts were dismissed. [DISCLOSED]
- **Facts admitted:** Before leaving Google, he downloaded approximately 14,000 files from an internal password-protected SVN server and transferred them to his personal laptop. He also downloaded Google Drive files, including a 61-page "Chauffeur Weekly Update" that he accessed after resigning. He admitted he intended to use the weekly update to benefit himself and Uber. [DISCLOSED]
- **Sentence:** 18 months in prison, a $95,000 fine, $756,499.22 in restitution to Waymo, and three years of supervised release. His surrender date was delayed because of COVID-19. [DISCLOSED]
- **Later:** He received a full pardon from President Trump in January 2021. [DISCLOSED]

**Important:** This is a conviction based on a guilty plea, not a contested trial finding. A pardon does not change the admitted facts or the guilty plea. Civil litigation between Waymo and Uber is separate and outside the scope of this brief.

## 2. Timeline

| Date | Event | Label |
|---|---|---|
| Apr 2007 | Joins Google as part of the VuTool team. | DISCLOSED |
| 2009 | Co-founds Google's self-driving car program, Project Chauffeur. | DISCLOSED |
| May 2015 | Begins discussions with Uber, according to the government's sentencing memorandum. | DISCLOSED (government filing) |
| Late 2015 | Begins planning a new self-driving company, initially 280 Systems, later Ottomotto; discussions with Uber intensify in December 2015. | DISCLOSED |
| About a week before Dec 11, 2015 | Requests SVN credentials and downloads the required access software. He had not been a regular SVN user. | DISCLOSED (sentencing memo) |
| Dec 11, 2015 | Downloads approximately 14,000 Project Chauffeur files from Google's internal SVN server to his Google-issued laptop. | DISCLOSED |
| Dec 14, 2015 | Transfers those SVN files from the Google laptop to his personal laptop. | DISCLOSED |
| Dec 20, 2015 | Meets with Uber's CEO. | DISCLOSED (sentencing memo) |
| Dec 21, 2015 | Uploads Chauffeur LiDAR files to his personal Dropbox account. | DISCLOSED (sentencing memo) |
| Jan 4, 2016 | Downloads about five Chauffeur files from Google Drive to his personal laptop; meets Uber executives. | DISCLOSED (sentencing memo) |
| Jan 9 to 12, 2016 | Uber and Ottomotto negotiate milestone payments tied to LiDAR development. | DISCLOSED (sentencing memo) |
| Jan 11, 2016 | Downloads the "Chauffeur Weekly Update" from Google Drive to his personal laptop. | DISCLOSED |
| Jan 12 and Jan 25, 2016 | Holds Ottomotto recruitment meetings at his home; current Google employees attend. Offer letters distributed January 25. | DISCLOSED (sentencing memo) |
| Jan 27, 2016 | Resigns from Google without notice. | DISCLOSED |
| Feb 22, 2016 | Uber and Ottomotto sign a draft term sheet; Schedule A-1 ties incentive pay to LiDAR milestones. | DISCLOSED (sentencing memo) |
| Feb 24, 2016 | Last accesses the Chauffeur Weekly Update on his personal laptop, nearly a month after leaving Google, as shown by a third-party review of the laptop. | DISCLOSED |
| Aug 2016 | Uber acquires Ottomotto. | DISCLOSED |
| 2019 | Federal indictment charges 33 counts of theft and attempted theft of trade secrets. | DISCLOSED |
| Mar 19, 2020 | Plea agreement filed; plea to one count. | DISCLOSED |
| Aug 4, 2020 | Sentenced to 18 months, fine, restitution, and supervised release. | DISCLOSED |
| Jan 2021 | Full pardon. | DISCLOSED |

## 3. What the record does not say

- **How the investigation started.** The plea agreement cites a third-party review of his laptop. The public record does not say who ordered that review, when it began, how the laptop was obtained, or whether Google had an internal alert before the review. [UNKNOWN]
- **What Google's monitoring saw in real time.** The record does not disclose whether DLP, SIEM, or UEBA tools flagged the SVN download, or whether the activity was noticed before he resigned. [UNKNOWN]
- **How the files were transferred to the personal laptop.** The plea says they were transferred; the method is not disclosed. [UNKNOWN]
- **Whether he sat for an internal subject interview.** Not disclosed. [UNKNOWN]
- **Uber's knowledge or role beyond the plea.** The plea says he intended to benefit Uber. It does not establish what Uber knew or whether any Uber employee was part of a conspiracy. [UNKNOWN]
- **The exact terms of any civil resolution.** Separate from this criminal case and not relied on here. [UNKNOWN]

## 4. The investigative failure and the win

**The failure, as the record frames it:**

- A senior employee with unusual, one-time access to a password-protected source repository requested credentials shortly before downloading about 14,000 files and transferring them to a personal laptop. [DISCLOSED]
- He uploaded LiDAR files to a personal Dropbox account and downloaded strategy documents from Google Drive. [DISCLOSED]
- He attended recruitment meetings with current Google employees while still employed and resigned without notice. [DISCLOSED]
- He still had the Chauffeur Weekly Update on his personal laptop and accessed it weeks after leaving. [DISCLOSED]

**The win:**

- A third-party forensic review of the laptop established the post-resignation access. That forensic evidence, plus his admissions, supported a federal criminal case. [DISCLOSED]
- The prosecution treated this as criminal trade secret theft, not just a breach of policy. The sentencing judge called it "the biggest trade secret crime I have ever seen." [DISCLOSED]
- The case ended in a guilty plea, a prison sentence, a fine, restitution, and supervised release. [DISCLOSED]

**My read:** The criminal track worked, but it was retrospective. The visibility came from a later forensic review, not from real-time detection. The lesson is that the "let it ride" strategy only works if you can see the activity before the person walks out the door. If you cannot see the repository download, the personal-device transfer, or the Dropbox upload in real time, you are not running surveillance. You are waiting for a forensic review and a subpoena.

## 5. Control gaps this case exposes

| Layer | What the case suggests | What I would test or fix |
|---|---|---|
| Access | A manager who was not a regular SVN user requested credentials and pulled 14,000 files in one session. | Alert on first-time or rare repository access, especially by senior staff and on the eve of a resignation. Enforce need-to-know. |
| Data volume | Bulk download from a source repository. | DLP and UEBA rules for large transfers, compressed archives, repository exports, and off-hours or single-session downloads. |
| Destination | Transfer to a personal laptop, upload to personal Dropbox. | Block or alert on personal cloud storage and USB or peer-to-peer transfer from corporate devices. Use CASB and endpoint controls. |
| Offboarding | He resigned without notice; files remained on a personal device; he accessed one after leaving. | Offboarding checklist, exit interview, device return, certificate of data return, and immediate access revocation. Preserve logs before closure. |
| Recruiting | Home meetings with current employees and offer letters before resignation. | Conflict-of-interest reporting, duty-of-loyalty reminders, and monitoring for concurrent venture activity. |
| Referral | Forensic review produced evidence that supported a federal prosecution. | Build a relationship with law enforcement and counsel before an incident, so the referral path is clear when the facts cross from policy to crime. |

## 6. What I would have done differently

[SIMULATED professional reconstruction. The public record does not disclose Google's internal decisions.]

1. **Preserve on the first anomaly, not after the exit.** If the SVN access alert fired, preserve the Google laptop, authentication logs, Google Drive audit logs, and network logs before confronting anyone.
2. **Do not rely on the subject to return the personal laptop.** A personal device is outside the company's control. Preservation requires consent, legal process, or law enforcement involvement. That is why the third-party review mattered.
3. **Keep the subject in the dark while the network is mapped.** Quietly review who else attended the home meetings, what files moved, where they went, and who stood to benefit. Do not call him in for an exit interview while he still controls evidence.
4. **Coordinate the criminal referral early.** Trade secret theft affecting interstate products can be a federal crime. The referral is not a handoff of responsibility; it is a parallel track with counsel, HR, and law enforcement.
5. **Plan the endgame around the departure date.** If a resignation is coming, preserve first, revoke access at the right moment, and prepare an injunction or referral if evidence shows the data will be used. The worst outcome is a quiet exit with the files still on a personal laptop.

## 7. Glossary hooks from this case

- **Data staging and exfiltration:** collecting files from SVN and Google Drive, then moving them to a personal laptop and Dropbox.
- **Egress and shadow IT:** unsanctioned personal cloud storage and personal devices.
- **UEBA and DLP:** the controls that should flag first-time bulk access and large outbound transfers.
- **Forensic acquisition and chain of custody:** the third-party laptop review that showed post-resignation access.
- **Criminal referral and parallel proceedings:** the civil and criminal tracks, the indictment, the plea, and sentencing.
- **Trade secret vs. confidential information:** the Chauffeur Weekly Update met the legal definition of a trade secret, which is why the criminal count survived the plea.

## 8. What remains unknown

- What alerted Google or its counsel to review the laptop.
- Whether Google's internal monitoring flagged the activity in real time.
- The specific transfer method from the Google laptop to the personal laptop.
- Whether Levandowski was interviewed internally or provided a written explanation before leaving.
- What Uber's internal investigation found, and what the civil case resolved.
- Whether any other employee faced employment or legal consequences.
