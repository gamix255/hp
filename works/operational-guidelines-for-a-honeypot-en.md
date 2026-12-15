Machine-translated version; the Japanese version is the authoritative original.

# Operational Guidelines for a Honeypot

---

## Document information

- Title: Operational Guidelines for a Honeypot
- Version: 2026-12-14-01
- Date created: 2026-12-14
- Author: Mototsugu Ohgami (ORCID: 0009-0001-6971-5755)
- License: CC BY 4.0 (this policy document itself)
- Revision history: See Section 8

## 1. Overview

This document describes the concepts and mechanisms used in the actual operation of a honeypot. It is disclosed as an example of operation, in view of its public benefit.

This document covers technical measures for operation. It does not cover legality assessment or legal advice. Readers must judge the legality of actual operation in light of the laws and regulations of their own country or organization.

In addition, this document presents the basic policy based on actual operation (the baseline of our own server) from the technical side, and does not present the details of operation itself.

This document (especially Sections 4 and 7) is not terms of use, but a summary of our views. It provides no warranty and does not indicate the results of any legal investigation. Nor does it guarantee that the contents of this document represent all of our activities.

At the time of writing, I am employed as an ICT security professional and am an independent researcher; this research is not my full-time occupation, and I conduct it in my private time. Within a limited budget and time, my purpose is learning for myself and my personal associates in the context of CTI (cyber threat intelligence). At the same time, as a contribution to society, I may provide observations (excerpts or necessary parts) as described in Section 7 (7.4, 7.5) and publish my findings.

## 2. Premises

This document is intended to be read as an example of honeypot operation in a Japanese environment in 2026.

The operation of security products must comply with the domestic laws and social standards of each country.

This document does not recommend operating honeypots. If you operate a honeypot publicly, it is recommended that you do so only after sufficient experience operating general public servers.

Terms specific to this document are defined in the text where they appear. Other terms follow common usage.

## 3. Limitations and scope

### 3.1 Limitations

This document does not disclose in detail all of our attempts. This is intended to guard against attacks that take aim at the location and characteristics of the actual server.

In addition, this server is run in his spare time by an independent researcher whose primary work lies elsewhere. Because of the limitations on what can be done, this document should be read as an example (operational guidelines for this server) rather than as an introduction to best practices.

### 3.2 Scope

This document covers technical measures and an overview of activities in operation. It is not operational rules, and details of the actual server and the like are outside its scope. The positioning of this document, including that legality assessment and legal advice are outside its scope, is as described in Section 1.

## 4. Operational policy

- It is implemented as a dedicated honeypot machine. It is used only to observe actual attack activity, and no other public content is envisaged at present.
- Observed content that is not usable for abuse and can be used by defenders may be used (see also Section 7).
- As an asset used for personal activities, we aim for a configuration that does not carry high risk.
- For the time being, low-interaction honeypots are the mainstay, and we refrain from using high-interaction honeypots designed specifically as honeypots. When a high-interaction honeypot is used to capture specific attacks, safety is considered individually, and what is prepared is consistent with the overall direction of this document.
- It is operated not only as a honeypot but also as a sensor for scanners targeting the entire Internet.
- Basically, we do not engage in luring. We do not provoke via email or social media.

## 5. Implementation

### 5.1 Construction measures

- For configuration management (management and reproduction of work), configuration by scripts written with idempotence in mind is the basis.
- For configuration management (management of configuration results), configuration files are kept under version control.
- Hardening and service startup are designed with post-incident response in mind, in case the server is compromised.
- Services specific to the honeypot stop upon restart.

In the web content, a warning is displayed to the effect that this is a private server and access is prohibited, and this intent is also indicated to machines by means such as robots.txt. As described in Section 4, since this is a dedicated honeypot machine, the data recorded here is basically access intended for the honeypot, or access due to operational error or negligence (exceptions such as sender spoofing are conceivable).

### 5.2 Saving sensor logs and communication records for compromise response

Communication records are obtained for content judged technically reasonable. This includes TCP/UDP flow logs (5-tuple) and packet captures addressed to some operational ports. The handling of the obtained information is described in Section 7.

### 5.3 Hardening

Hardening is performed not only to make intrusion difficult, but also with post-incident response in mind in case of intrusion.

- To prepare for post-incident response, audit trails of the honeypot and actual services are kept by means of necessary auditing functions and the like.
- Attention is paid to auditability, so that attacks from routes other than those expected are less likely to succeed, and can be responded to if they occur.
- A mechanism to detect file tampering is operated, so that the presence or absence of changes can be checked when a breach is suspected.
- Automatic application of security updates and known-vulnerability reporting functions are used.
- Attacks that adversely affect others (including reflection attacks) are basically suppressed.
- Similarly, outbound access is restricted under certain conditions to limit the impact on third parties.

### 5.4 Honeypot services

At this stage, low-interaction services are used in combination with production-like services that are generally difficult to compromise.

Cowrie is used for the low-interaction service, operated with outbound access prohibited and file writing prohibited. As production-like services, a static web server and a mail service with its own user authentication, configured so that actual mail cannot be sent or received, are envisaged. These are hardened real services and are not designed specifically as honeypots.

### 5.5 Placement of the honeypot/sensor server

As a general rule, placement is envisaged in a location where use is permitted by the administrator of the network where it is placed. We do not disclose the details of the placement, but this server is placed in Japan.

## 6. Rapid post-incident response

- A contact point is published in security.txt, and communications are received on a mobile device at all times.
- In the event of an anomaly, the honeypot process can be stopped by remotely stopping or restarting the server. Preparations are made for remote operation from a mobile device.

## 7. Handling of acquired information

### 7.1 Basic policy

The purpose is learning for myself and my personal associates, based on the observations. I personally have full, unrestricted access to the total volume of the acquired records (hereinafter "raw data"), for this learning purpose only. Partial access may be granted to my personal associates only for educational purposes and for the defense of their own organizations. Our policy is not to redistribute raw data.

Provision and use of anything other than raw data is limited to the statistical data, observations, and findings described in 7.3 to 7.5. Here, observations include feature values (IOC candidates, patterns, pre-aggregation indicators, etc.).

### 7.2 Retention period and deletion policy

- Retention periods: careful measures are being taken, but rather than sharing our own knowledge, we would like readers to refer to primary sources and best practices; therefore this is omitted from this document.
- Deletion: likewise omitted from this document.

### 7.3 Internal use of statistical data and observations

Statistical data and trend materials may be used to improve the skills of organizations I am involved with. Raw IP addresses and the like are not included in these.

In addition, distinctive individual observations useful for learning and defense may be used to improve the skills and defensive capabilities of organizations I am involved with.

### 7.4 Provision to threat intelligence organizations and services

Observations (excerpts or necessary parts) may be fed back to CTI-related organizations and services and various threat intelligence providers. Similarly, necessary parts may be disclosed to threat intelligence platforms to a reasonable extent.

### 7.5 Application to research

Findings may be summarized and published on preprint servers and the like.

## 8. Review and revision

Because this document does not describe the details of actual operation, it will not necessarily be revised from time to time to reflect changes in operation. No review cycle is set.

Revision history:

- 2026-12-14 First edition

## 9. Use of AI

Generative AI was used for proofreading, organizing the structure, translation, and checking the description (pointing out gaps from the standpoint of general document structure). It was also used to assist in exploring prior information, including legal frameworks, and in cross-checking the operational status against the descriptions in this document. The exploration of legal frameworks was preliminary and, being outside the main purpose, is excluded from the scope of this document.
Generative AI is not an author. The decisions on content and the writing are the author's, and responsibility for the content rests with the author.
