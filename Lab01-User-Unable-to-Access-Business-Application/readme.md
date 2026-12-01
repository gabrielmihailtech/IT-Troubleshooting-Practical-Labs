# Lab 01 – User Unable to Access a Business Application

## 1. Lab Overview

**Lab Type:** Simulated IT Support Incident  
**Support Level:** Level 1  
**Incident ID:** INC-2026-001  
**Application:** Company ERP System  
**Category:** Application Support / Authentication Troubleshooting  
**Status:** Resolved – Simulated

### Objective

Investigate and resolve a user authentication issue affecting access to a business-critical ERP application.

The exercise focuses on user communication, account verification, authentication logs, incident isolation, root cause analysis and resolution verification.

**Environment:** This lab was completed as an AI-assisted simulation. No live Active Directory environment, ERP server or production user account was accessed.

---

## 2. Original Incident Ticket

**Incident ID:** INC-2026-001  
**Reported by:** Sarah Collins  
**Department:** Purchasing  
**Priority:** P3 – Medium  
**Reported at:** 09:15 AM  
**Issue:** Unable to access ERP application

### User Description

"Hi IT Support,

I am trying to access our ERP system to process purchase orders, but I cannot log in this morning.

I was able to use the application yesterday without any problems.

I need access to continue my purchasing work.

Could someone please help?

Thanks,

Sarah"

---

## 3. Initial Investigation

The investigation began by collecting additional information from the user.

### Questions Asked

- Did anything unusual happen during the previous ERP session?
- Was the application closed normally?
- Were any changes made before the issue occurred?
- What exact error message appeared during login?

### User Feedback

Sarah confirmed that the ERP application worked normally the previous day and that she closed it around 16:30.

She also confirmed that she could sign in to her Windows workstation.

However, ERP authentication failed with the following message:

```text
Authentication failed.
Unable to validate user credentials.

Error Code: AUTH-104
```

### Initial Assessment

The problem appeared to involve authentication, but there was insufficient evidence to determine whether the cause was related to the user's credentials, workstation, ERP application or authentication service.

---

## 4. Investigation Steps and Evidence

### Step 1 – User Account and Permissions

The ERP account information was reviewed.

**Simulated results:**

| Check | Result |
|---|---|
| Username | scollins |
| Account status | Active |
| Account type | Standard User |
| Assigned role | Purchasing Operator |
| Last successful login | 12 Nov 2026 – 08:47 |
| Last logout | 12 Nov 2026 – 16:32 |
| Recent role changes | None |

**Finding:**

Sarah's account was active and had the expected purchasing permissions. No recent role changes were recorded.

### Step 2 – Authentication History and Application Updates

The simulated ERP authentication logs were examined.

```text
13 Nov 2026

08:58:12 AUTH-104 scollins Login failed
09:02:36 AUTH-104 scollins Login failed
09:21:44 AUTH-104 scollins Login failed

12 Nov 2026

16:32:07 INFO scollins Normal logout
08:47:19 INFO scollins Login successful
```

No ERP application updates or scheduled maintenance were recorded between 12 and 13 November.

**Finding:**

The previous ERP session ended normally. Multiple authentication failures were recorded the following morning.

### Step 3 – Incident Scope Verification

Three additional employees were contacted in the simulated environment.

| User | Department | ERP Login |
|---|---|---|
| Michael | Purchasing | Successful |
| Emma | Finance | Successful |
| David | Warehouse | Successful |

**Finding:**

Other employees could access the application successfully.

The available evidence suggested that the problem was specific to Sarah rather than a general ERP outage.

### Step 4 – Account and Authentication Service Verification

The account and authentication configuration were checked.

**Simulated results:**

| Check | Result |
|---|---|
| Account enabled | Yes |
| Account locked | No |
| Password expired | No |
| Last password change shown | 28 Oct 2026 |
| Force password change | No |
| Failed login attempts | 3 |
| ERP authentication method | Windows Active Directory |
| ERP authentication service | Running |
| Domain Controller connectivity | Available |
| General authentication service errors | None reported |

**Finding:**

The account was not disabled or locked, and no general authentication service failure was reported.

The displayed password-change record was not sufficient to establish which password Sarah was currently using.

### Step 5 – Workstation Isolation Test

Sarah attempted to access the ERP application from a second company workstation.

**Simulated results:**

```text
Workstation 2

Authentication failed.
Unable to validate user credentials.

Error Code: AUTH-104
```

Another employee successfully accessed the ERP application from the same workstation.

**Finding:**

The issue occurred on two different workstations, reducing the likelihood of a workstation-specific problem.

### Step 6 – Active Directory Authentication Investigation

A controlled domain authentication test was performed in the simulation.

The test failed, and the following Windows security event was supplied:

```text
Event ID:       4625
Account:        CORP\scollins
Logon Type:     2
Status:         0xC000006D
Sub Status:     0xC000006A
Result:         Authentication failed
```

**Log interpretation:**

- Event ID 4625 indicates a failed Windows logon.
- Status 0xC000006D indicates an authentication failure.
- Substatus 0xC000006A indicates that the supplied password was incorrect.

**Finding:**

Active Directory rejected the credentials supplied during the test.

The authentication issue was not limited to the ERP application.

---

## 5. Root Cause Analysis

During a follow-up discussion, Sarah remembered that she had changed her company password through a self-service password reset portal the previous evening.

However, she continued using her previous password when accessing the ERP application.

The simulation demonstrated the concept of **Windows Cached Credentials**, which may allow a user to sign in to a previously used Windows workstation without a fresh successful authentication against the Domain Controller.

### Root Cause

The user was attempting to access the ERP application using an outdated password following a password change.

The ERP application required authentication against Active Directory and rejected the old credentials.

---

## 6. Resolution

Sarah was asked to attempt authentication using her updated password.

No administrative password reset was necessary.

### Simulated Verification Results

| Verification | Result |
|---|---|
| Active Directory authentication | Successful |
| ERP login | Successful |
| Purchasing functionality | Verified |
| User confirmation | Received |

### User Confirmation

"I tried logging in with my new password, and it worked! I can now access the ERP system and process purchase orders normally."

**Final Status:** Resolved – Simulated

---

## 7. Lessons Learned

1. Collect detailed information before making configuration changes.
2. Determine whether an incident affects one user or multiple users.
3. Review account status, assigned permissions and authentication history.
4. Use workstation isolation tests to narrow down possible causes.
5. A successful Windows sign-in does not necessarily prove that Active Directory has validated the current password.
6. Windows Event ID 4625 and its associated status codes can provide useful authentication evidence.
7. Avoid unnecessary password resets when the issue can be resolved through verification.
8. Escalate account changes when they exceed Level 1 support permissions.
9. Confirm that the user can perform their normal business activities before closing the incident.

---

## 8. Skills Practised

- Level 1 Incident Investigation
- User Communication
- ERP Application Support
- Active Directory Authentication Troubleshooting
- Windows Security Log Interpretation
- Incident Scope Identification
- Workstation Isolation Testing
- Root Cause Analysis
- Resolution Verification

---

## 9. Lab Disclaimer

This laboratory is based on a realistic, AI-assisted IT Support simulation.

All users, accounts, authentication logs, ERP messages, incident records and investigation results are fictional.

The investigation decisions were made during an interactive troubleshooting exercise. No actual production system was accessed or modified.

**Lab 01 Status: Completed**
