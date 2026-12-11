# Phishing Response &amp; Intelligence Automation (v2)

![Power Automate](https://img.shields.io/badge/Power%20Automate-0066FF?style=flat-square&logo=powerautomate&logoColor=white) ![Dataverse](https://img.shields.io/badge/Dataverse-088142?style=flat-square) ![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?style=flat-square&logo=powerbi&logoColor=white) ![Microsoft Teams](https://img.shields.io/badge/Microsoft%20Teams-6264A7?style=flat-square&logo=microsoftteams&logoColor=white)

Automates the ingestion, parsing and logging of **user-reported phishing emails**. It removes manual data entry and gives the security team real-time metrics.

## How it works

```mermaid
flowchart LR
    A[User reports phish<br/>shared mailbox] --> B[Parse sender &amp; details<br/>Power Automate]
    B --> C[(Incident record<br/>Dataverse)]
    C --> D[Analyst review<br/>Teams]
    C --> E[Threat dashboard<br/>Power BI]
```

## Key features

- **Parsing logic:** *HTML to text* and *split* expressions pull the original attacker address from the forwarded email body
- **Audit first:** a Dataverse row is written immediately, so an audit trail exists before an analyst approves anything
- **Live dashboard:** Power BI tracks threat volume, the most-targeted users and remediation status
- **Compliance alignment:** a central, immutable log of every reported incident supports CMMC audit requirements

---

<sub>Built by <b>Alejandro (Alex) Cortez</b> · Founder &amp; Chief Solutions Architect, <a href="https://syntengrovision.com">Syntengro Vision</a> · San Diego, CA</sub>
