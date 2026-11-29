---
layout: default
title: Privacy Policy
permalink: /privacy/
---

# Privacy Policy for WorkPulse for Jira

**Effective Date:** October 12, 2026  
**Last Updated:** November 29, 2026  

## 1. Introduction
Welcome to **WorkPulse - Timesheets & Team Capacity for Jira** ("WorkPulse", "we", "our", or "us"). We respect your privacy and are committed to protecting the confidentiality and integrity of your data. This Privacy Policy explains how WorkPulse operates within Atlassian Cloud.

---

## 2. Architecture & Data Storage (Atlassian Forge)
WorkPulse is built natively on **Atlassian Forge**, Atlassian's secure cloud app development platform.

* **Zero Data Egress:** Your Jira issue details, worklogs, user profiles, and sprint metrics are processed directly within Atlassian's managed cloud infrastructure. We do not transmit, replicate, or store your issue or worklog data on any external third-party servers or databases.
* **Storage Location:** App configuration settings (such as team definitions, working calendar models, and member role configurations) are stored exclusively using the **Atlassian Forge Storage API** within your Jira tenant.
* **No Cookies or Tracking:** WorkPulse does not use external tracking pixels, ad cookies, or third-party analytics trackers.

---

## 3. Data We Access
WorkPulse only accesses data necessary to calculate timesheets, capacity, and agile reports:
1. **Jira Issue Data:** Issue keys, summaries, issue types, status categories, time estimates, time spent, labels, and relevant custom fields.
2. **Worklogs:** Worklog authors, timestamps, logged hours, and comments for reporting.
3. **User Profiles:** Atlassian account IDs, display names, and Jira avatar URLs for team matrix visualization.

---

## 4. Third-Party Integrations
* **None.** WorkPulse makes no calls to services outside Atlassian. Public holiday calendars are computed inside the app (no external holiday API), avatars fall back to locally generated initials, and all calculations, exports (Excel/CSV) and visualizations run in the Jira interface or in the Forge backend runtime.

---

## 5. Data WorkPulse Stores (Forge Storage)
In addition to Jira data that is read on demand and not copied, WorkPulse stores the following inside Atlassian Forge Storage of your Jira site:
* Team definitions, member working schedules, leave / time-off records and public-holiday overrides.
* WorkPulse roles of users (Atlassian account IDs) and, if configured, cost / billable rates and budgets.
* Timesheet approval records, locked periods, governance rules and an audit log of worklog changes (account IDs, issue keys, durations, timestamps).
* Notification settings and weekly reminder digests.
* Each user's chosen interface language (keyed by Atlassian account ID). Without a choice, WorkPulse follows the user's Jira language.

These records are needed to provide the app's features and are deleted when the app is uninstalled, per Atlassian Forge data retention policies.

---

## 6. Permissions (Scopes)
WorkPulse requests the following Jira Cloud permissions via its manifest:
* `read:jira-work`: Read Jira issues, worklogs, and project configurations.
* `write:jira-work`: Create, update and delete worklogs, update assignees and issue dates when explicitly requested by users, and remove worklogs that violate a locked or approved period.
* `read:jira-user`: Display team members and assignees.
* `read:project:jira`: List projects for filters.
* `read:board-scope:jira-software`, `read:board-scope.admin:jira-software`, `read:sprint:jira-software`: Read boards, board configuration and sprints for sprint and velocity reports.
* `manage:jira-configuration`: Read the members of Jira administrator groups (`GET /rest/api/3/group/member`) so Jira administrators automatically receive the WorkPulse Admin role and can recover access when no WorkPulse administrator is left. WorkPulse does not change any Jira configuration with this scope.
* `storage:app`: Store the app data listed in section 5 inside Atlassian Forge Storage.

---

## 7. GDPR and Data Subject Rights
WorkPulse does not keep copies of Jira data outside Atlassian Cloud:
* User data deletion, rectification, or export requests for Jira data are governed directly by your Atlassian Jira Cloud administration.
* Requests concerning the records in section 5 can be sent to the support contact below; a WorkPulse administrator can also edit or remove them in the app.
* WorkPulse takes part in Atlassian's personal data reporting. Every week it reports the Atlassian account IDs it stores. When Atlassian reports an account as closed, WorkPulse deletes that person's records (role, settings, leaves, timesheet approvals, allocations, preferences) and anonymises remaining references such as audit log entries. When a profile has changed, cached names and avatars are dropped and read again from Jira.
* Uninstalling the application deletes all app storage associated with your Jira site per Atlassian Forge data retention policies.

---

## 8. Contact & Support
For any questions or privacy inquiries regarding WorkPulse:
* **Support Email:** `ozgunbalta@icloud.com` (Monday to Friday, 09:00-18:00 GMT+3)

---

[← WorkPulse for Jira]({{ '/' | relative_url }})
