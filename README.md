Project Title: Phishing Response & Intelligence Automation (v2)

Objective: Automate the ingestion, parsing, and logging of reported phishing emails to eliminate manual data entry and provide real-time metrics.

Tech Stack: Power Automate (Shared Mailbox Trigger), Microsoft Dataverse, Power BI, Microsoft Teams.

Key Features:

Logic Isolation: Utilized HTML to Text and Split expressions to parse original attacker addresses directly from the email body.

Data Integrity: Implemented an immediate Dataverse "Add a Row" operation to ensure an audit trail exists prior to analyst approval.

Business Intelligence: Developed a live Power BI dashboard tracking threat volume, top targeted users, and remediation status.

Security Alignment: Adheres to CMMC-level auditing requirements by maintaining a centralized, immutable log of all reported security incidents.
