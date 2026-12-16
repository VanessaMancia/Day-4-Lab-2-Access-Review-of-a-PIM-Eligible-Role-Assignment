# Day 4 · Lab 2 — Access Review of a PIM-Eligible Role Assignment

> **Status:** In progress · **Date:** <YYYY-MM-DD> · **Course:** CyberAndChill SC-300 Hands-On Bootcamp

## Objective

Create a one-time access review of the **eligible** Directory Readers assignment from Lab 1, have the
participant review their own access (approve with a required reason), verify the decision from the
admin side and in the audit log, then stop the review with **no automatic application** of results.

## Why this matters

Eligible access is still access. Access reviews give organizations a repeatable way to confirm that
people still need privileged roles, with a recorded decision and justification. Self-review is used
here only to demonstrate mechanics; it does **not** provide independent separation of duties.

## Environment (sanitized)

- **Tenant:** Nonproduction lab tenant (tenant ID redacted)
- **Licensing:** Microsoft Entra ID P2 (trial), one seat assigned, to the participant only
- **Configuring account:** SC300-Lab-Admin (Privileged Role Administrator)
- **Reviewer / subject:** SC300-Lab-Helpdesk (Members (self))
- **Reviewed role:** Directory Readers, eligible assignments only (expires 12/16/2026 4:01 PM, from Lab 1)
- **Excluded by design:** Pre-existing active service principal on Directory Readers

## Walkthrough

### Step 1 — Name and schedule the review

**ID Governance → Privileged Identity Management → Microsoft Entra roles → Access reviews → New.**
Name = SC300-Lab-Role-Review, Start = today, Frequency = One time, End = tomorrow.

<p align="center">
  <img width="589" height="277" alt="image" src="https://github.com/user-attachments/assets/2ebdd62d-8a88-41d5-82ec-018a1856e760" />
  <br><em>Figure 2.1 — One-time review named SC300-Lab-Role-Review, 12/15-12/16/2026.</em>
</p>

### Step 2 — Limit the role, assignment type, and reviewer

Users = All users and groups (limited by the role and assignment type), Inactive users only = False,
Role = Directory Readers only, Assignment type = **Eligible assignments only**, Reviewers = **Members (self)**.

<p align="center">
  <img width="311" height="179" alt="image" src="https://github.com/user-attachments/assets/62397959-b31a-4751-96b9-3f16922a1b95" />
  <br><em>Figure 2.2 — Only Directory Readers selected.</em>
</p>

<p align="center">
  <img width="532" height="241" alt="image" src="https://github.com/user-attachments/assets/1ee8f466-8b6d-47fc-9dd5-71f078a35144" />
  <br><em>Figure 2.3 — Eligible assignments only; reviewers = Members (self).</em>
</p>

### Step 3 — Keep the result non-disruptive

Upon completion: Auto apply = **Disable**, If reviewers don't respond = **No change**, no notification recipients.
Advanced: Show recommendations = Disable, Require reason on approval = **Enable**, Mail notifications = Disable,
Reminders = Disable.

<p align="center">
  <img width="427" height="125" alt="image" src="https://github.com/user-attachments/assets/eee9cdd3-5813-4e5f-8126-4ce815f86587" />
  <br><em>Figure 2.4 — Auto apply disabled; no change on non-response; no completion notifications.</em>
</p>

<p align="center">
  <img width="422" height="152" alt="image" src="https://github.com/user-attachments/assets/20e0c2da-c674-4ac5-ac2e-a8df05ceb0d6" />
  <br><em>Figure 2.5 — Reason required on approval; recommendations, mail notifications, and reminders disabled.</em>
</p>

### Step 4 — Verify the saved review

Results showed exactly one subject (the participant), Not reviewed. Settings read back Auto apply = Disable
and No change for non-response. Review status reached **Active** before the participant continued.

<p align="center">
  <img width="721" height="194" alt="image" src="https://github.com/user-attachments/assets/dfb112b5-b2dd-41d0-bb65-5ba5be210f1b" />
  <br><em>Figure 2.6 — Exactly one subject, Not reviewed.</em>
</p>

<p align="center">
  <img width="503" height="224" alt="image" src="https://github.com/user-attachments/assets/a20041c7-bfd5-4847-8457-8c75cd6e344c" />
  <br><em>Figure 2.7 — Saved completion settings read back (not re-saved).</em>
</p>

### Step 5 — Review as the participant

Participant's own session: **PIM → Review access → Microsoft Entra roles → SC300-Lab-Role-Review**.
Selected own row, reason = *SC300 lab self-review: retain the temporary Directory Readers eligibility for the
remaining governed exercise*, **Approve** once. Remaining went from 1 to 0.

<p align="center">
  <img width="731" height="334" alt="image" src="https://github.com/user-attachments/assets/b7c407d9-5aa4-4d0e-9657-147b76e4b34e" />
  <br><em>Figure 2.8 — Participant's review: Directory Readers, reason required, Remaining 1.</em>
</p>

<p align="center">
  <img width="736" height="351" alt="image" src="https://github.com/user-attachments/assets/4eecb386-e944-4f03-b570-081c610f407b" />
  <br><em>Figure 2.9 — Row selected with justification before Approve.</em>
</p>

<p align="center">
  <img width="727" height="298" alt="image" src="https://github.com/user-attachments/assets/4089ae04-164c-46af-8416-c1667238c1a8" />
  <br><em>Figure 2.10 — Approval confirmed; Remaining 0.</em>
</p>

### Step 6 — Independently verify the decision

Admin session: Results showed **Approved**, Reviewed by = participant. Audit logs showed **Approve decision**,
Status = Success, initiated by the participant.

<p align="center">
  <img width="716" height="185" alt="image" src="https://github.com/user-attachments/assets/5424b692-e9bb-4f86-8096-3439e5651642" />
  <br><em>Figure 2.11 — Admin read-back: one Approved result reviewed by the participant.</em>
</p>

<p align="center">
  <img width="377" height="377" alt="image" src="https://github.com/user-attachments/assets/dfc67228-4880-4d55-9ef5-d46d18beb306" />
  <br><em>Figure 2.12 — Approve decision audit event, Success.</em>
</p>

### Step 7 — Stop the review

**Overview → Stop → Yes.** Status = Complete, Not reviewed 0, Approved 1, Denied 0. Results were **not**
applied; the eligibility kept its original expiry.

<p align="center">
  <img width="713" height="314" alt="image" src="https://github.com/user-attachments/assets/0221dc27-8ce7-4360-a747-47b1b2daa4e9" />
  <br><em>Figure 2.13 — Review Complete: Approved 1, Denied 0, Not reviewed 0.</em>
</p>

## Verification

- [ ] One expiring eligibility, one P2-covered subject/self-reviewer
- [ ] Participant approved with a required reason
- [ ] Admin read-back and successful approval audit agree
- [ ] Review completed after the decision, with no automatic application
- [ ] AU-scoped role, eligibility, pre-existing service principal, and P2 allocation preserved

## Cleanup

- **Review:** Stopped/Complete; kept for inspection (not deleted, not applied)
- **Eligibility from Lab 1:** Removed on <YYYY-MM-DD> by SC300-Lab-Admin (or expired 12/16/2026 4:01 PM)

## Lessons learned

- An approval is a review decision, not a new assignment or activation.
- "All users and groups" in a role review is limited by the selected role and assignment type.
- <your notes>

## Privacy note

Tenant IDs, object IDs, request/correlation IDs, IP addresses, and full UPNs are blurred in all
screenshots. No credentials, MFA codes, or tokens appear in this repository.
