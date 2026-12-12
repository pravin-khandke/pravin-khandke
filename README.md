<div align="center">

# Pravin Khandke

**Applied researcher and systems architect. Human-in-the-loop AI and autonomous agent systems for collaborative workflows.**

<img alt="IEEE Senior Member" src="https://img.shields.io/badge/IEEE-Senior%20Member-00629B?style=flat-square">
<img alt="SAS Eminent Fellow Member" src="https://img.shields.io/badge/SAS-Eminent%20Fellow%20Member-1F6FEB?style=flat-square">
<img alt="SCRS Fellow" src="https://img.shields.io/badge/SCRS-Fellow-702963?style=flat-square">
<img alt="Peer reviewer: 73 papers across 27 venues" src="https://img.shields.io/badge/Peer%20review-73%20papers%20across%2027%20venues-3D444D?style=flat-square">
<br>
<a href="https://orcid.org/0009-0004-9693-9334"><img alt="ORCID 0009-0004-9693-9334" src="https://img.shields.io/badge/ORCID-0009--0004--9693--9334-A6CE39?style=flat-square&logo=orcid&logoColor=white"></a>
<a href="https://scholar.google.com/citations?user=e8zPvu8AAAAJ"><img alt="Google Scholar" src="https://img.shields.io/badge/Google%20Scholar-profile-4285F4?style=flat-square&logo=googlescholar&logoColor=white"></a>
<a href="https://www.linkedin.com/in/pravin-khandke"><img alt="LinkedIn" src="https://img.shields.io/badge/LinkedIn-pravin--khandke-0A66C2?style=flat-square&logo=linkedin&logoColor=white"></a>
<a href="mailto:pravin.khandke@ieee.org"><img alt="Email" src="https://img.shields.io/badge/Email-pravin.khandke%40ieee.org-D14836?style=flat-square&logo=gmail&logoColor=white"></a>

</div>

---

I build systems where an automated decision can be wrong and a person still has to answer for it. Twenty six years in, mostly enterprise integration before agent systems. The question I keep working on is the same one, which is where a machine should stop and wait for a human.

Alongside the engineering I review other people's research on the same problems. That work is independent of any employer, and it is the part of my record I can point to most precisely.

## What I work on

- **Human oversight as a timing problem.** Not whether a person is in the loop, but when the agent should stop and hand over. How that threshold is measured, and what the record has to show when someone overrides it.
- **Agent and tool security.** I treat the channel between an agent and its tools as a security boundary rather than a connector. I reproduced attacks against the Model Context Protocol in a lab and measured what a layered mitigation stack does to the exposure.
- **Guardrails a person can read and run.** An age-banded standard for children's AI use, and the engine that enforces it. It is written so a parent or a principal can follow the rules without reading code.
- **Reconciliation a person confirms.** open-reconcile reads bank statements and ACH files and scanned checks. It proposes which open invoices each payment settles. Nothing is approved until a person checks the evidence for each proposal. That human confirmation step is the whole design point.

## Public work

| Repository | What it does | Stack |
|---|---|---|
| [open-reconcile](https://github.com/pravin-khandke/open-reconcile) | Open source bank reconciliation, released in December 2026 under the Apache License 2.0. The app reads bank statements and ACH files and scanned checks, then proposes which open invoices each payment settles. A person confirms every match before an allocation file goes to an ERP. | Java and Spring Boot with PostgreSQL and React |
| [safe-ai-for-kids](https://github.com/pravin-khandke/safe-ai-for-kids) | A one page, age banded standard for children's AI use, plus the guardrail engine that turns its rules into code. Policy text is parsed from the standard, never copied. | Python |
| [hitl-intervention-timing](https://github.com/pravin-khandke/hitl-intervention-timing) | Simulation testbed for the intervention timing framework in my IEEE IEMCON 2026 paper. | Python |
| [identity-aware-mcp-server](https://github.com/pravin-khandke/identity-aware-mcp-server) | Identity aware MCP server. OAuth 2.1 token validation through JWKS, tool level RBAC, and delegation chain audit logging. | Python |
| [ci-orchestrator](https://github.com/pravin-khandke/ci-orchestrator) | Portable local testing and CI orchestration. Runs the affected tests, watches the pipeline, and reports what actually failed. | TypeScript |
| [attestant](https://github.com/pravin-khandke/attestant) | A verifier for autonomous work. Derives what an agent claims from the systems of record and reports every disagreement. | Python |
| [scalable-event-driven-retail](https://github.com/pravin-khandke/scalable-event-driven-retail) | Research implementation behind the event driven retail data collection paper, built on ActiveMQ Artemis. | Java |

## Research

Four DOI registered publications appeared in 2026, and three of them are sole authored. The fourth is co authored with me as third author. A fifth paper was presented in September 2026, and its proceedings are not yet indexed.

- *Toward Human-in-the-Loop Intervention Timing for Autonomous Agent Systems: A Sequential Decision Framework and Simulation Testbed.* IEEE IEMCON 2026, presented at UC Berkeley. Sole author. [DOI](https://doi.org/10.1109/ieeeiemcon202670252.2026.11794842)
- *A Threat Model and Illustrative Security Assessment of the Model Context Protocol: Attack Reproduction and a Layered Mitigation Stack for Stateless Streamable-HTTP Operation.* GEn-CITy 2026, University of Southampton Malaysia. Co-author and presenting author, September 2026. Presented and not yet indexed.
- *Designing Adaptive Human-in-the-Loop Interfaces for Enhanced Collaborative Incident Management.* International Journal of Computer Applications, 2026. Sole author. [DOI](https://doi.org/10.5120/ijca8b1e2a0394d8)
- *Scalable Event-Driven Architectures for Distributed Retail Data Collection Using ActiveMQ Artemis.* IEEE ICCBI 2026, presented in Dubai. Sole author. [DOI](https://doi.org/10.1109/iccbi68589.2026.11619835)
- *An Event-Driven Context-Aware Framework for Margin-Preserving Dynamic Pricing in High-Velocity Retail Commerce Systems.* IEEE IWIS 2026. Third author. [DOI](https://doi.org/10.1109/iwis70716.2026.11667738)

Identifiers for each are on [ORCID](https://orcid.org/0009-0004-9693-9334).

## Peer review and program committees

Reviewing is the part of this work I take most seriously. A review is often the only close reading a paper gets before it is published, and an author learns more from one specific objection than from a paragraph of praise.

- **73 papers reviewed across 27 IEEE and international venues**, including IEEE IECON 2026 and IEEE GLOBECOM 2026. Reviews are spread across Asia, Europe, the Middle East and North America.
- **Technical program committees** for IEEE AIIoT 2026, SIME 2026, and the NGSME 2026 IEEE workshop.
- **Academic judging** at the Georgia Tech Capstone Design Expo, and on capstone and research projects at Kennesaw State University.

## Talks and writing

- **Extract Summit 2026**, Austin. "The Naive AI Trap: Why Finance-Grade Extraction Needs Hybrid Agents," in the Financial Data track. [Speaker listing](https://www.extractsummit.io/speakers)
- **Kennesaw State University Cybersecurity Speaker Series**, invited industry speaker. "Adversarial Resilience: Building AI Systems That Survive Hostile Environments." [Recording](https://mediaspace.kennesaw.edu/media/Pravin+Khandke%2C+Adversarial+Resilience+-+Building+AI+Systems+That+Survive+Hostile+Environments/1_nwq9lkce)
- **Presented papers** at IEEE ICCBI 2026 in Dubai, GEn-CITy 2026 at the University of Southampton Malaysia, and IEEE IEMCON 2026 at UC Berkeley.

Longer technical writing lives on my [blog](https://pravin-khandke-blog.blogspot.com), on [dev.to](https://dev.to/pravin-khandke), and on [HackerNoon](https://hackernoon.com/u/pravinkhandke).

---

<sub>Based in Atlanta, Georgia. Last updated December 2026.</sub>
