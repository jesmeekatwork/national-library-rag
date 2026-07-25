
# Section 9 — Enterprise Data, Naming & Metadata Standards

## 9.1 Purpose

This section establishes the authoritative enterprise standards for identifiers, naming conventions, metadata, document naming, temporal representation, and lifecycle status across the National Library (NL). These standards ensure consistency, interoperability, traceability, and governance for all enterprise information assets.

The standards defined here apply to organizational records, collections, memberships, business processes, assets, documents, transactions, and future enterprise datasets. Individual records shall inherit these standards unless an approved enterprise standard explicitly defines a specialization.

---

## 9.2 Enterprise Identifiers

Enterprise identifiers are permanent, unique, and organization-wide.

| Identifier | Purpose | Example Format |
|---|---|---|
| Branch_ID | Branch or facility identifier | BR0001 |
| Department_ID | Department identifier | DEP0001 |
| Position_ID | Workforce position identifier | POS0001 |
| Member_ID | Library member identifier | MEM000001 |
| Collection_ID | Collection identifier | COL000001 |
| Transaction_ID | Business transaction identifier | TRX000001 |
| Document_ID | Enterprise document identifier | DOC000001 |
| Asset_ID | Physical or digital asset identifier | AST000001 |

Each identifier uniquely represents one logical enterprise entity throughout its lifecycle.

---

## 9.3 Naming Standards

Standardized prefixes shall be used throughout the enterprise.

| Entity | Prefix | Example |
|---|---|---|
| Branch | BR | BR0001 |
| Department | DEP | DEP0001 |
| Position | POS | POS0001 |
| Member | MEM | MEM000001 |
| Collection | COL | COL000001 |
| Transaction | TRX | TRX000001 |
| Document | DOC | DOC000001 |
| Asset | AST | AST000001 |

Names shall be concise, descriptive, nationally standardized, and free of local abbreviations that conflict with enterprise terminology.

---

## 9.4 Metadata Standards

All enterprise records shall support a common metadata model.

| Metadata Field | Purpose |
|---|---|
| Created_Date | Record creation timestamp |
| Modified_Date | Most recent update timestamp |
| Status | Current lifecycle state |
| Owner | Responsible organizational owner |
| Classification | Business or information classification |
| Version | Controlled revision number |
| Security_Level | Assigned information security level |

Additional metadata may extend this baseline but shall not replace or redefine these core attributes.

---

## 9.5 Document Naming Convention

Enterprise documents shall follow a consistent naming pattern to improve discoverability and lifecycle management.

**Recommended pattern**

`<Document_Type>_<Subject>_<Identifier>_<Version>`

Example:

`Policy_Borrowing_DOC000145_v1.0`

Document names shall:
- Use approved enterprise terminology.
- Avoid special characters except underscore and period where appropriate.
- Include the enterprise identifier where applicable.
- Reflect the current controlled version.

---

## 9.6 Date & Time Standards

The National Library adopts **ISO 8601** for all dates and timestamps.

Examples:

- Date: `2026-07-25`
- Date and Time: `2026-07-25T14:30:00Z`
- Date and Time with offset: `2026-07-25T14:30:00+05:30`

A single enterprise standard ensures interoperability across organizational records and future information systems.

---

## 9.7 Status Standards

Approved enterprise lifecycle status values include:

| Status | Description |
|---|---|
| Draft | Under preparation or review |
| Active | Approved and in operational use |
| Archived | Retained for historical or regulatory purposes |
| Retired | Permanently withdrawn from active use |

Specialized domains may define additional statuses provided they remain compatible with these enterprise lifecycle states.

---

## 9.8 Enterprise Rules

The following enterprise rules apply to all identifiers and metadata:

- Every enterprise record shall have one permanent unique identifier.
- Identifiers are immutable after assignment.
- Controlled version management shall be maintained for governed records.
- Child records inherit applicable metadata from their governing entity unless explicitly overridden by an approved enterprise standard.
- Naming conventions shall remain nationally standardized.
- Metadata shall be maintained throughout the entire record lifecycle.
- Enterprise identifiers shall never be reused for different entities.
- Changes to naming or metadata standards require enterprise governance approval.

---

## 9.9 Future Dependencies

All future sections and specifications—including employee records, collection records, membership records, transactions, documents, assets, reports, audit logs, policies, operational records, and metadata definitions—shall conform to the Enterprise Data, Naming & Metadata Standards established in this section.

No future enterprise artifact shall introduce conflicting identifier formats, naming conventions, metadata definitions, or lifecycle standards.
