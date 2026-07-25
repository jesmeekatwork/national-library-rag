
# Section 7 — Membership & Patron Framework

## 7.1 Purpose

This section establishes the authoritative enterprise framework for membership within the National Library (NL). It standardizes membership categories, lifecycle stages, privileges, metadata, status values, and enterprise governance rules.

This framework defines **membership types and standards**, not individual members. All future member records, borrowing services, reservation processes, notifications, digital access, and patron-related operational records shall conform to this specification.

---

## 7.2 Membership Categories

| Member Type ID | Membership Category | Description |
|---|---|---|
| MEM001 | Student | Individuals enrolled in recognized educational institutions. |
| MEM002 | Faculty | Academic teaching and instructional personnel. |
| MEM003 | Researcher | Individuals conducting scholarly or professional research. |
| MEM004 | Public Member | Members of the general public. |
| MEM005 | Government Member | Personnel from public sector organizations. |
| MEM006 | Institutional Member | Educational, research, or cultural organizations. |
| MEM007 | Corporate Member | Approved private-sector organizations. |
| MEM008 | Visitor | Temporary users with limited access privileges. |

Membership category identifiers are permanent enterprise identifiers.

---

## 7.3 Membership Lifecycle

Membership follows a standardized lifecycle:

1. Registration
2. Identity Verification
3. Approval
4. Activation
5. Renewal
6. Suspension (where applicable)
7. Termination

Each lifecycle transition is governed by enterprise rules and recorded in organizational systems.

---

## 7.4 Membership Privileges

| Privilege | Description |
|---|---|
| Borrowing | Borrow eligible collection materials within approved limits. |
| Digital Access | Access approved online collections and digital services. |
| Research Access | Access research-oriented resources where authorized. |
| Special Collections | Access controlled collections subject to eligibility. |
| Inter-library Loans | Request approved resource sharing between library locations. |
| Reading Rooms | Use designated reading and study facilities. |

Privileges are determined by membership category and organizational policy.

---

## 7.5 Membership Metadata

Every membership shall define standardized metadata.

| Metadata Field | Description |
|---|---|
| Member_Type_ID | Membership category identifier |
| Membership_Category | Standardized category name |
| Borrowing_Limit | Maximum borrowing entitlement |
| Membership_Duration | Standard validity period |
| Renewal_Policy | Renewal rules applicable to the category |
| Status | Current membership status |
| Identity_Verification | Verification requirement |
| Digital_Access_Level | Authorized level of digital access |

Future member records shall inherit this metadata structure.

---

## 7.6 Membership Status

Approved enterprise status values include:

| Status | Meaning |
|---|---|
| Pending | Awaiting review or activation. |
| Active | Fully authorized membership. |
| Inactive | Temporarily not in use. |
| Suspended | Privileges temporarily restricted. |
| Expired | Membership validity has ended. |

Only standardized status values shall be used.

---

## 7.7 Enterprise Rules

The following enterprise rules apply to all memberships:

- Every membership has a unique permanent Membership ID.
- Every member has one primary membership category at a time.
- Borrowing eligibility is determined by membership category and current status.
- Membership renewal follows standardized enterprise rules.
- Identity verification is required before activation.
- Membership privileges are governed consistently across all organizational locations.
- Digital access rights align with approved membership entitlements.
- Membership records shall maintain standardized metadata throughout their lifecycle.

---

## 7.8 Future Dependencies

Future sections including Employee Records, Borrowing Services, Reservations, Payments, Notifications, Digital Services, Identity Management, Access Control, Operational Records, Reporting, and Membership Transactions shall conform to the Membership & Patron Framework defined in this section.

No future specification shall introduce membership categories, lifecycle stages, metadata structures, or privilege models that conflict with this framework.
