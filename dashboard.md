# Datadog Sales Intelligence Dashboard
**Territory: ISH Perfect Fit** | **Last Updated: 2026-03-30** | **AE: Bella Nowak**

---

## Dashboard Summary

| # | Account | Fit Score | Top Signal | Priority Product |
|---|---------|-----------|------------|-----------------|
| 1 | Torq | **HIGH** | $140M Series D, $1.2B valuation (Jan 2026) | Infra, APM, Log Mgmt, Cloud Cost |
| 2 | Airship | **MEDIUM-HIGH** | AI Agents launch, RCS Messaging, 323 employees | APM, Infra, Synthetics |
| 3 | VGS (Very Good Security) | **MEDIUM-HIGH** | Visa partnership expansion, 5B+ tokens stored | APM, SIEM, Infra, Cloud Cost |
| 4 | ProjectDiscovery | **MEDIUM-HIGH** | RSAC 2025 winner, Neo platform launch (Mar 2026) | Infra, APM, Cloud Cost |
| 5 | Hyperproof | **MEDIUM-HIGH** | Acquired Expent.ai (Oct 2025), AI launch at RSA 2026 | APM, Log Mgmt, Infra |
| 6 | Finch | **MEDIUM** | Fortune 500 wins, 120K employers connected, 150 employees | APM, Synthetics, Infra |
| 7 | Britive | **MEDIUM** | Cisco Duo partnership (Feb 2026), PAM awards | APM, Infra, Log Mgmt |
| 8 | Forward Networks | **MEDIUM** | New CRO hire (Dec 2025), Infoblox partnership | APM, Infra, Synthetics |
| 9 | Canvas Medical | **MEDIUM** | Best in KLAS 2026, Hyperscribe AI launch | APM, Infra, SIEM (HIPAA) |
| 10 | runZero | **MEDIUM** | Exposure mgmt platform launch (Mar 2025), hiring | Infra, APM, Log Mgmt |
| 11 | Radiant Security | **MEDIUM** | AI SOC category leader per SACR, RSA 2026 | Infra, APM, Cloud Cost |
| 12 | Elicit | **MEDIUM** | $22M Series A (Feb 2025), 60-75% YoY growth | Infra, APM, LLM Obs, Cloud Cost |
| 13 | Gravwell | **MEDIUM** | $15.4M Series A (Oct 2025), 100%+ YoY growth | Infra, APM *(Note: SIEM competitor)* |
| 14 | Sidero Labs | **MEDIUM** | Talos Linux adoption (Roche, Ubisoft, Nokia), VMware integration | Infra (K8s), APM |
| 15 | Binarly | **MEDIUM** | Platform 3.5 launch, board advisor hires, DistrictCon 2026 | Infra, APM, Log Mgmt |

---

## Detailed Account Briefs

---

### 1. Torq — gotorq.com
**Fit Score: HIGH** | **Employees: 350+** | **Funding: $332M total**

#### Datadog Fit Hypothesis
- **Massive-scale event processing infrastructure**: Torq's platform autonomously manages millions of security tasks for enterprises like Marriott, PepsiCo, and Uber. Their agentic AI SOC architecture means distributed microservices processing enormous volumes of security events in real-time. This creates deep observability challenges across ingestion pipelines, AI inference layers, and remediation workflows. **→ APM + Distributed Tracing**
- **Rapid scaling post-$140M raise**: With 300% revenue growth in 2025 and plans to hire 200 people in 2026, Torq's infrastructure is scaling fast. Cloud spend is likely ballooning. **→ Cloud Cost Management + Infrastructure Monitoring**
- **Multi-region, compliance-driven deployment**: Serving enterprises in regulated industries (financial services, hospitality) plus expanding into FedRAMP/federal markets via Merlin Ventures. Needs centralized log management and security monitoring across global deployments. **→ Log Management + SIEM**

#### Outreach Triggers
- **$140M Series D at $1.2B valuation** (January 2026) — led by Merlin Ventures
- **300% revenue growth** in 2025
- **Hiring 200 employees** in 2026 across global operations
- **Federal/public sector expansion** via Merlin Ventures partnership
- Offices in New York, Tel Aviv, Japan, Germany, Amsterdam, London — multi-region infra footprint growing

#### Target Contacts
| Persona | Title Target | Rationale |
|---------|-------------|-----------|
| CTO | CTO / Co-founder Leonid Belkind | Technical decision-maker; architecting the AI agent platform that needs deep observability |
| VP Engineering | VP/Director of Engineering | Owns the infrastructure scaling plan tied to 200-person hiring wave |
| Head of Platform/SRE | Platform Engineering Lead | Directly responsible for reliability of the event processing pipeline |
| CFO / VP Finance | CFO or VP Finance | Cloud cost optimization conversation as spend scales with 300% revenue growth |
| CISO | Head of Security | Dog-fooding angle — security company needs to demonstrate its own security posture |

#### Competitive Landscape
- Likely using a mix of cloud-native tools (CloudWatch, GCP Operations) given multi-cloud deployment
- As a security automation company, they may have evaluated Splunk or Elastic for log aggregation
- Possible Grafana/Prometheus stack for infra metrics given engineering culture
- **Positioning**: Datadog's unified platform eliminates tool sprawl as Torq scales across regions; single pane of glass for APM + Logs + Infra is critical when onboarding 200 engineers

#### Suggested Outreach Angle
> "Torq is scaling infrastructure to support 300% revenue growth and 200 new hires — exactly the inflection point where fragmented monitoring creates blind spots. Datadog's unified observability platform (APM + Infra + Logs + Cloud Cost) gives your platform team a single view across your multi-region agentic AI infrastructure, so you can scale without sacrificing reliability or burning cloud budget."

---

### 2. Airship — airship.com
**Fit Score: MEDIUM-HIGH** | **Employees: 323** | **Funding: $114-218M total**

#### Datadog Fit Hypothesis
- **High-throughput messaging infrastructure**: Airship delivers billions of push notifications, SMS, in-app messages, and now RCS messages across multiple channels. Latency and delivery reliability are existential — a slow or failed notification is lost revenue for their brand customers. **→ APM + Distributed Tracing + Synthetics**
- **AI agents and real-time personalization**: Their July 2025 AI Agents launch adds inference-layer complexity. Monitoring AI model performance, latency, and error rates across customer experience workflows is a new observability surface. **→ APM + LLM Observability**
- **Multi-channel expansion (RCS, SMS, Push, In-App)**: Each channel adds a new integration surface, new failure modes, and new SLA requirements. **→ Infrastructure Monitoring + Synthetics**

#### Outreach Triggers
- **AI Agents launch** (July 2025) — new AI-driven CX capabilities
- **RCS Messaging launch** (October 2025) — new channel = new infra
- **Merkle + Salesforce Marketing Cloud partnership** (November 2025)
- **Gartner Magic Quadrant inclusion** (2025) — scaling to meet enterprise expectations
- **Cross-channel feature expansion** (May 2025)

#### Target Contacts
| Persona | Title Target | Rationale |
|---------|-------------|-----------|
| VP Engineering | VP/SVP Engineering | Owns the messaging platform reliability and AI agent infrastructure |
| Head of Platform | Director of Platform Engineering | Responsible for the multi-channel delivery pipeline |
| SRE Lead | Principal SRE / Reliability Lead | Push notification SLAs are mission-critical; DD Synthetics + APM fit |
| CTO | CTO | Strategic buyer for unified observability across expanding product surface |
| VP Product | VP Product (AI/Data) | AI Agents initiative needs observability for model performance |

#### Competitive Landscape
- Historically likely using a mix of tools — possibly New Relic or custom dashboards given their scale and age (founded 2009)
- May have Splunk or ELK for log aggregation
- Competitors in their space (Braze, MoEngage) are known Datadog customers — reference-able
- **Positioning**: As Airship adds AI agents and RCS channels, their monitoring needs are outgrowing point solutions; consolidation onto Datadog reduces operational overhead

#### Suggested Outreach Angle
> "With the AI Agents launch and RCS messaging rollout, Airship is adding entirely new infrastructure surfaces that need real-time observability. Datadog can give your platform team end-to-end visibility from message ingestion through AI personalization to delivery confirmation — across every channel — with the APM depth and Synthetics proactive monitoring your enterprise customers expect."

---

### 3. VGS (Very Good Security) — vgs.io
**Fit Score: MEDIUM-HIGH** | **Employees: ~200** | **Funding: $104M total**

#### Datadog Fit Hypothesis
- **PCI-compliant vault infrastructure at massive scale**: VGS stores 5 billion+ tokens and handles 70% of all US cards. Their vault is the critical path for payment transactions — any latency or downtime directly impacts customer revenue. Deep APM tracing through the tokenization pipeline is essential. **→ APM + Distributed Tracing**
- **Compliance and audit logging**: Operating in PCI DSS, SOC 2 environments means comprehensive logging with retention, tamper-proof audit trails, and security monitoring. Datadog's SIEM and compliance-ready log management are directly relevant. **→ Log Management + SIEM + Cloud Security Management**
- **Multi-PSP orchestration complexity**: VGS manages card data across multiple payment service providers. Each integration point is a potential failure mode requiring synthetic monitoring and API performance tracking. **→ Synthetics + APM**

#### Outreach Triggers
- **Visa partnership expansion** for AI-driven commerce (April 2025)
- **3D Secure (3DS) single API integration** launch (November 2025)
- **Agent Connect event** — AI-driven payments initiative (January 2026)
- **5 billion tokens milestone** and 10-year anniversary (June 2025)
- Active investment in AI-powered payment capabilities

#### Target Contacts
| Persona | Title Target | Rationale |
|---------|-------------|-----------|
| CTO | CTO | Strategic decision-maker for platform reliability at token-vault scale |
| VP Engineering | VP Engineering / Head of Platform | Owns the vault infrastructure and multi-PSP integrations |
| Head of Security | CISO / VP Security | PCI compliance monitoring, audit log management, SIEM needs |
| VP Finance | CFO / VP Finance | Cloud cost optimization as transaction volumes grow with Visa partnership |
| Head of SRE | SRE Lead / Director of Reliability | Directly manages uptime for the tokenization pipeline |

#### Competitive Landscape
- Given PCI requirements, likely using a combination of Splunk (for compliance logging) and cloud-native tools
- May have ELK stack for log aggregation, possibly some Prometheus/Grafana for metrics
- **Positioning**: Datadog's PCI DSS compliance, unified APM + Logs + SIEM, and out-of-box payment transaction monitoring make it the only platform that covers both the engineering and compliance teams' needs in one place

#### Suggested Outreach Angle
> "Processing 5 billion tokens across 70% of US cards means VGS can't afford blind spots in their payment infrastructure. Datadog's PCI-compliant observability platform unifies APM, log management, and SIEM — giving your engineering team real-time visibility into tokenization latency while providing your compliance team the audit trails they need, all without managing separate tools."

---

### 4. ProjectDiscovery — projectdiscovery.io
**Fit Score: MEDIUM-HIGH** | **Employees: ~50-75** | **Funding: $25M+ (Series A)**

#### Datadog Fit Hypothesis
- **Compute-intensive scanning at massive scale**: Nuclei has run 10 billion+ scans. The new Neo platform performs autonomous penetration testing — spinning up environments, running exploits, capturing evidence. This is extremely compute-heavy, distributed infrastructure. **→ Infrastructure Monitoring + Cloud Cost Management**
- **Cloud-native SaaS platform serving enterprise customers**: ProjectDiscovery Cloud serves Fastly, Microsoft, Cloudflare, and GitLab. Enterprise SLAs demand reliability monitoring, performance tracking, and incident management. **→ APM + Synthetics**
- **Rapid growth post-Series A**: RSAC Innovation Sandbox winner, launching Neo commercially — growth trajectory means infrastructure complexity is increasing fast. **→ APM + Log Management**

#### Outreach Triggers
- **Neo platform commercial launch** (March 2026) — major new product = major new infra
- **2025 RSAC Innovation Sandbox winner** — market validation, growth accelerating
- **RSA 2026 exhibitor** (Booth #3131) — visible, momentum
- **Enterprise customer base** includes Fastly, Microsoft, Cloudflare, GitLab
- 100,000+ security practitioners using open-source tools

#### Target Contacts
| Persona | Title Target | Rationale |
|---------|-------------|-----------|
| CTO / Co-founder | CTO | Technical architecture decisions for Neo platform infrastructure |
| VP Engineering | VP/Director of Engineering | Scaling the scanning infrastructure and Neo's autonomous testing |
| Head of Cloud/Platform | Platform Engineering Lead | Manages the cloud infrastructure powering 10B+ scans |
| Head of Product | VP Product | Neo launch needs observability to ensure enterprise SLAs |
| CEO | CEO | Series A company — CEO likely involved in platform decisions |

#### Competitive Landscape
- As a security-focused engineering org, likely running Prometheus/Grafana or cloud-native monitoring
- Open-source DNA suggests preference for composable tools — may resist all-in-one
- **Positioning**: Frame Datadog as the observability layer that scales with their scanning infrastructure; Cloud Cost Management is a strong hook given compute-intensive workloads

#### Suggested Outreach Angle
> "Launching Neo while scaling a scanning platform that's processed 10 billion+ scans means your infrastructure complexity is about to jump. Datadog gives ProjectDiscovery real-time visibility across your distributed scanning engine, helps manage cloud compute costs for autonomous pentesting workloads, and provides the APM depth your enterprise customers like Cloudflare and GitLab expect from a critical security vendor."

---

### 5. Hyperproof — hyperproof.io
**Fit Score: MEDIUM-HIGH** | **Employees: 180** | **Funding: $77M+ total**

#### Datadog Fit Hypothesis
- **GRC platform handling sensitive compliance data**: Hyperproof manages compliance workflows for Reddit, Fortinet, Appian, and Outreach. The platform ingests, processes, and stores sensitive audit evidence — requiring robust monitoring for performance, security, and data integrity. **→ APM + SIEM + Log Management**
- **AI capabilities rollout**: AI Guided Experiences (RSA 2026) and Hyperproof AI (Sep 2025) add inference workloads and new failure modes to monitor. **→ APM + LLM Observability**
- **Post-acquisition integration**: Integrating Expent.ai's third-party risk management adds new services, new data flows, and new infrastructure to observe. **→ Infrastructure Monitoring**

#### Outreach Triggers
- **Acquired Expent.ai** (October 2025) — integration = new infra complexity
- **AI Guided Experiences launch at RSA 2026** (March 2026) — new AI workloads
- **Hyperproof AI launch** (September 2025) — AI search and summarization
- **Trust Management Solution launch** (April 2025) — new product surface
- **2025 SmartBrief Innovation Award in AI**
- **PitchBook shows an October 2025 deal** (details behind paywall — unconfirmed, worth investigating)

#### Target Contacts
| Persona | Title Target | Rationale |
|---------|-------------|-----------|
| CTO | CTO | Architecture decisions for AI integration and Expent.ai merge |
| VP Engineering | VP Engineering | Owns platform reliability across growing product surface |
| Head of Platform | Director of Platform/DevOps | Managing the post-acquisition infrastructure consolidation |
| CEO | CEO Craig Unger | Founder-CEO, likely involved in strategic vendor decisions at this stage |
| Head of Security | CISO / VP Security | GRC company needs to demonstrate its own compliance posture |

#### Competitive Landscape
- Likely cloud-native stack (AWS or GCP) with standard monitoring tools
- May use Splunk or ELK for logging given compliance focus
- Competitors (AuditBoard, Anecdotes) are at similar scale — not known Datadog references
- **Positioning**: As a GRC company, Hyperproof understands compliance requirements — Datadog's SOC 2 Type II and security posture story resonates directly with their buyer persona

#### Suggested Outreach Angle
> "Integrating Expent.ai while launching AI Guided Experiences means Hyperproof is expanding its infrastructure footprint at exactly the moment complexity is highest. Datadog's unified platform lets your team monitor the merged application stack, track AI inference performance, and maintain the compliance posture your customers expect from a GRC leader — without adding yet another tool to manage."

---

### 6. Finch — tryfinch.com
**Fit Score: MEDIUM** | **Employees: 150** | **Funding: $68M total**

#### Datadog Fit Hypothesis
- **API reliability at Fortune 100 scale**: Finch connects 120,000 employers and syncs records for nearly 10% of the US workforce. Their unified employment API is on the critical path for payroll deductions and benefits enrollment — any downtime or latency directly impacts workers' paychecks. **→ APM + Synthetics + API Monitoring**
- **Complex integration surface**: Finch maintains connections to hundreds of payroll and HR systems, each with different APIs, rate limits, and reliability profiles. Monitoring connection health across this surface is a core operational challenge. **→ Synthetics + Infrastructure Monitoring**
- **Scaling to meet enterprise requirements**: Fortune 100 customers demand SLAs, uptime guarantees, and audit trails that require enterprise-grade observability. **→ APM + Log Management**

#### Outreach Triggers
- **Fortune 500 / Fortune 100 customer wins** in 2025 (financial services, retirement recordkeeper)
- **120K employers connected** — infrastructure at meaningful scale
- **G2 Leader recognition** (2026) in Unified APIs and Financial Data APIs
- **150 employees** — right-sized for Datadog mid-market motion
- Targeting 90% coverage of US payroll market

#### Target Contacts
| Persona | Title Target | Rationale |
|---------|-------------|-----------|
| CTO / Co-founder | CTO Jeremy Zhang | Co-founder, owns the API platform architecture |
| VP Engineering | VP/Director of Engineering | Manages reliability across hundreds of HR system integrations |
| Head of Platform | Head of Platform/Infrastructure | Responsible for connection durability and uptime |
| Head of Security | VP Security / Compliance | Financial data handling requires compliance-grade monitoring |
| CEO / Co-founder | CEO Ansel Parikh | Series B company — likely involved in vendor decisions |

#### Competitive Landscape
- YC company, likely running modern cloud-native stack
- May use a mix of Prometheus/Grafana, Honeycomb, or lightweight APM tools
- **Positioning**: As Finch serves Fortune 100s, they need enterprise-grade observability; API monitoring + Synthetics for proactive connection health checks is the strongest hook

#### Suggested Outreach Angle
> "When your API is on the critical path for 10% of the US workforce's payroll deductions, API reliability isn't just an engineering metric — it's a business-critical SLA. Datadog's APM and Synthetics give Finch proactive monitoring across your 120K employer connections, so your team catches integration degradation before your Fortune 100 customers do."

---

### 7. Britive — britive.com
**Fit Score: MEDIUM** | **Employees: ~50-75** | **Funding: $36M total**

#### Datadog Fit Hypothesis
- **API-first, multi-cloud privileged access platform**: Britive's agentless, API-first cloud PAM platform operates across AWS, Azure, GCP, and SaaS environments. Monitoring API performance, privilege-granting latency, and policy enforcement across multiple clouds requires deep observability. **→ APM + Infrastructure Monitoring**
- **Zero Standing Privilege enforcement in real-time**: Dynamic, runtime privilege minting means any latency in Britive's system directly blocks users from accessing resources. SLA-critical performance. **→ APM + Synthetics**
- **Security company handling sensitive access data**: As a PAM provider, Britive's own security posture is existential. Comprehensive logging, anomaly detection, and security monitoring are table stakes. **→ Log Management + SIEM**

#### Outreach Triggers
- **Cisco Duo partnership** (February 2026) — Continuous Zero Trust initiative
- **CyberSecurity Breakthrough Award** — "PAM Solution of the Year" (October 2025)
- **Global InfoSec Award** (April 2025)
- **Aragon Research recognition** for Agentic Identity (June 2025)
- **SACR 2026 PAM Market Report** — recognized as "Third Gen PAM" leader

#### Target Contacts
| Persona | Title Target | Rationale |
|---------|-------------|-----------|
| CTO / Co-founder | CTO / Co-founder | Architecture decisions for multi-cloud PAM platform |
| VP Engineering | VP Engineering | Owns API performance and multi-cloud deployment reliability |
| Head of Security | CISO | Security company needs to monitor its own security posture |
| CEO | CEO | Series B company, likely in vendor decisions |
| DevOps Lead | Head of DevOps/Platform | IaC and PaC-driven architecture needs infrastructure monitoring |

#### Competitive Landscape
- Likely cloud-native monitoring (CloudWatch, Azure Monitor) given multi-cloud deployment
- May use open-source tools (Prometheus/Grafana) for metrics
- **Positioning**: Datadog's multi-cloud support and unified APM + Logs + Security monitoring is particularly relevant for a platform that must work across all major clouds

#### Suggested Outreach Angle
> "Britive's API-first PAM platform operates across every major cloud — which means your monitoring needs to as well. As you scale the Cisco Duo integration and expand enterprise adoption, Datadog's multi-cloud observability gives your team a unified view of API performance, privilege-granting latency, and security posture across AWS, Azure, and GCP from a single platform."

---

### 8. Forward Networks — forwardnetworks.com
**Fit Score: MEDIUM** | **Employees: ~100-150** | **Funding: $116M total**

#### Datadog Fit Hypothesis
- **Complex network modeling platform**: Forward Enterprise creates a mathematical model of the entire network. This compute-intensive modeling requires robust infrastructure monitoring and performance tracking. **→ Infrastructure Monitoring + APM**
- **Enterprise customer base with high SLA expectations**: Goldman Sachs is both a customer and investor. Enterprise network assurance customers expect high availability and fast query response times. **→ APM + Synthetics**
- **Post-Series D growth phase**: $116M raised with 139% YoY growth. Scaling engineering team under a new CRO means infrastructure is growing. **→ Infrastructure Monitoring + Cloud Cost Management**

#### Outreach Triggers
- **New CRO Bobby Condon hired** (December 2025) — go-to-market scaling = infra scaling
- **Infoblox Technology Alliance Partnership** (July 2025) — new integration surface
- **Global InfoSec Award winner** for third consecutive year (April 2025)
- **GigaOm Radar Outperformer** for third consecutive year

#### Target Contacts
| Persona | Title Target | Rationale |
|---------|-------------|-----------|
| CTO / Co-founder | CTO | Network modeling platform architecture and performance |
| VP Engineering | VP/Director of Engineering | Owns the compute infrastructure for network modeling |
| New CRO | CRO Bobby Condon | New hire, likely evaluating tools to support go-to-market scaling |
| Head of Platform | Head of Platform/SRE | Responsible for platform reliability as customer base grows |
| VP Product | VP Product | Infoblox integration and product expansion need observability |

#### Competitive Landscape
- Network-savvy engineering team likely running sophisticated monitoring already
- Possible Grafana/Prometheus stack or custom tooling
- **Positioning**: New CRO is a strong entry point — revenue scaling means platform reliability becomes critical; DD Synthetics for proactive monitoring of the network assurance platform itself

#### Suggested Outreach Angle
> "With a new CRO driving go-to-market expansion and enterprise customers like Goldman Sachs depending on Forward Enterprise, platform reliability is your growth engine. Datadog's APM and Infrastructure Monitoring gives your engineering team the visibility to keep the network modeling platform performant as you scale — and Cloud Cost Management helps your finance team keep compute costs in check."

---

### 9. Canvas Medical — canvasmedical.com
**Fit Score: MEDIUM** | **Employees: ~75-100** | **Funding: $44M total**

#### Datadog Fit Hypothesis
- **HIPAA-compliant healthcare platform**: Canvas Medical operates in a high-compliance environment where monitoring infrastructure must meet HIPAA requirements. Datadog's HIPAA-eligible services are directly relevant. **→ APM + Log Management (HIPAA) + SIEM**
- **AI workloads (Hyperscribe)**: The ambient AI copilot processes real-time clinical audio — latency and accuracy monitoring for AI inference is critical for patient safety. **→ APM + LLM Observability**
- **API-first EHR with Canvas SDK**: The open SDK means third-party developers are building on their platform. Monitoring API performance and third-party integration health is essential. **→ APM + Synthetics**

#### Outreach Triggers
- **Best in KLAS 2026** for Ambulatory Specialty EHR (February 2026) — market validation, growth ahead
- **Hyperscribe AI copilot launch** (March 2025) — new AI infrastructure needs
- **Canvas SDK general availability** (December 2024) — platform ecosystem growing
- **New sales leadership** from Elation Health (February 2025) — go-to-market scaling
- **ViVE 2026 exhibitor** — actively selling to health systems

#### Target Contacts
| Persona | Title Target | Rationale |
|---------|-------------|-----------|
| CTO | CTO | Architecture decisions for HIPAA-compliant AI infrastructure |
| CEO | CEO Adam Farren | New CEO (Sept 2024), likely evaluating vendor stack |
| VP Engineering | VP Engineering | Owns Hyperscribe AI performance and SDK reliability |
| Head of Security/Compliance | VP Security / Compliance Officer | HIPAA monitoring and audit trail requirements |
| Head of Infrastructure | Director of Infrastructure/DevOps | Managing the healthcare-grade cloud environment |

#### Competitive Landscape
- Healthcare companies often use AWS-native tools (CloudWatch) for HIPAA compliance simplicity
- May have basic monitoring in place, likely not a sophisticated observability stack
- **Positioning**: Datadog's HIPAA eligibility is a key differentiator — very few observability platforms offer this. Lead with compliance + AI monitoring combined.

#### Suggested Outreach Angle
> "Winning Best in KLAS and launching an AI copilot that processes live clinical audio means Canvas Medical's infrastructure requirements are becoming enterprise-grade. Datadog is one of the few observability platforms that's HIPAA-eligible out of the box — giving your team APM for Hyperscribe latency, log management for audit trails, and the compliance posture health systems expect, without building it yourself."

---

### 10. runZero — runzero.com
**Fit Score: MEDIUM** | **Employees: 75** | **Funding: $20M total**

#### Datadog Fit Hypothesis
- **Network discovery engine scanning enterprise environments**: runZero's platform discovers assets across large enterprise networks — compute-intensive scanning workloads with variable load patterns. **→ Infrastructure Monitoring + Cloud Cost Management**
- **SaaS platform with enterprise SLAs**: 30,000+ users including large enterprises. NPS of 82 signals strong customer expectations for reliability. **→ APM + Synthetics**
- **Growing post-platform-launch**: The March 2025 exposure management expansion represents a major product surface increase — more features means more infrastructure to monitor. **→ APM + Log Management**

#### Outreach Triggers
- **Exposure Management platform launch** (March 2025) — major product expansion
- **Rising in Cyber 2025** — Notable Capital's top 30 cybersecurity startups
- **CVE Numbering Authority (CNA) designation** (December 2025)
- **Aqaio European partnership** (July 2025) — international expansion
- **Actively hiring** — 100% remote, growing from 75 employees
- **RSA 2026 / BSides SF presence** (March 2026)

#### Target Contacts
| Persona | Title Target | Rationale |
|---------|-------------|-----------|
| CEO / Founder | CEO HD Moore (creator of Metasploit) | Founder-led company, likely involved in infra decisions |
| VP Engineering | VP/Director of Engineering | Owns the scanning engine and platform reliability |
| Head of Cloud/Platform | Platform Engineering Lead | Manages the SaaS infrastructure scaling with customer growth |
| Head of Product | VP Product | Exposure management expansion needs observability |

#### Competitive Landscape
- Founded by HD Moore (Metasploit creator) — deep security engineering culture
- Likely sophisticated internal tooling, possibly Prometheus/Grafana or open-source stack
- **Positioning**: As runZero expands from asset discovery to full exposure management, the observability surface grows; Datadog's infrastructure monitoring + APM provides the depth without the operational overhead of managing open-source stacks

#### Suggested Outreach Angle
> "Expanding from asset discovery into full exposure management means runZero's platform surface — and the infrastructure behind it — just got significantly larger. Datadog helps your team maintain the reliability and performance your 30,000+ users expect as you scale, with infrastructure monitoring that keeps pace with your growth and APM that traces performance across the expanded platform."

---

### 11. Radiant Security — radiantsecurity.ai
**Fit Score: MEDIUM** | **Employees: 60** | **Funding: $22.5M total**

#### Datadog Fit Hypothesis
- **AI-driven security platform processing alerts at scale**: Radiant's Agentic AI SOC automates triage, investigation, and remediation for 100% of alerts. The AI inference pipeline is the product — monitoring model performance, latency, and accuracy is existential. **→ APM + LLM Observability**
- **Multi-source alert ingestion**: Universal S3 Ingestor and multi-SIEM support means complex data pipeline infrastructure. **→ Infrastructure Monitoring + Log Management**
- **Growing startup in category-defining phase**: SACR recognition as "most unique value proposition" — scaling to meet demand. **→ Cloud Cost Management**

#### Outreach Triggers
- **SACR 2025 AI SOC landscape recognition** — "most unique value proposition"
- **Agentic AI SOC platform launch** — automating 100% of alert triage
- **Universal S3 Ingestor** and **Adaptive AI SOC** feature launches
- **RSA 2026 preparation** — active go-to-market momentum
- **60 employees across 5 continents** — distributed infrastructure

#### Target Contacts
| Persona | Title Target | Rationale |
|---------|-------------|-----------|
| CTO / Co-founder | CTO | AI inference pipeline architecture and performance |
| VP Engineering | VP/Head of Engineering | Owns platform reliability and scaling |
| Head of ML/AI | ML Engineering Lead | AI model monitoring and performance optimization |
| CEO | CEO | Series A company, involved in strategic vendor decisions |

#### Competitive Landscape
- As an AI SOC company, likely uses their own product for security monitoring
- Infrastructure monitoring likely cloud-native or Prometheus/Grafana
- **Positioning**: Datadog's LLM Observability + APM is uniquely positioned for companies where AI inference IS the product

#### Suggested Outreach Angle
> "When your AI agents are triaging 100% of security alerts for enterprise SOCs, the AI inference pipeline IS the product — and monitoring its performance, latency, and accuracy is non-negotiable. Datadog's APM and LLM Observability give Radiant's engineering team deep visibility into model performance across your agentic workflows, while Infrastructure Monitoring scales with your multi-region deployment."

---

### 12. Elicit — elicit.com
**Fit Score: MEDIUM** | **Employees: ~50-75** | **Funding: $31M total**

#### Datadog Fit Hypothesis
- **LLM-powered platform processing millions of research queries**: Elicit uses AI to search, summarize, and extract data from 125+ million papers for 2+ million researchers. LLM inference costs and performance are core business metrics. **→ APM + LLM Observability + Cloud Cost Management**
- **Rapid scaling post-Series A**: 60-75% YoY growth, ~$18-22M ARR, 50,000+ paying users. Infrastructure needs are growing fast. **→ Infrastructure Monitoring**
- **SOC 2 compliance achieved**: Enterprise customers require compliance-grade monitoring and logging. **→ Log Management + SIEM**

#### Outreach Triggers
- **$22M Series A** at $100M valuation (February 2025) — scaling capital
- **60-75% YoY growth** with ~$18-22M ARR
- **SOC 2 compliance achieved** — enterprise readiness
- **2+ million researchers** using the platform, 50K+ paying
- **Systematic Review and Research Agent** product expansions

#### Target Contacts
| Persona | Title Target | Rationale |
|---------|-------------|-----------|
| CEO / Founder | CEO Andreas Stuhlmüller | Founder-led, likely involved in infra decisions at this stage |
| CTO / Head of Engineering | CTO / VP Engineering | AI inference pipeline and platform scaling |
| Head of Infrastructure | Infrastructure/Platform Lead | Managing LLM compute costs and reliability |
| Head of ML | ML Engineering Lead | Model performance monitoring |

#### Competitive Landscape
- AI-native company likely using modern cloud-native tools
- May use Weights & Biases or MLflow for ML-specific monitoring
- **Positioning**: Datadog's LLM Observability is purpose-built for monitoring AI inference pipelines; Cloud Cost Management helps manage the GPU/LLM compute spend that's likely their largest cost center

#### Suggested Outreach Angle
> "At $18-22M ARR with 60-75% growth, Elicit's LLM inference costs are likely your fastest-growing expense line. Datadog's LLM Observability gives your team visibility into model performance and cost-per-query across 125 million papers, while Cloud Cost Management helps optimize the GPU spend that powers 2 million researchers' workflows."

---

### 13. Gravwell — gravwell.io
**Fit Score: MEDIUM** | **Employees: ~25-40** | **Funding: $22.4M total**

> **⚠️ Competitive Note**: Gravwell's data analytics and security platform overlaps with Datadog's Log Management and SIEM products. However, Gravwell needs to monitor its *own* platform infrastructure — and that's where Datadog fits.

#### Datadog Fit Hypothesis
- **High-performance data ingestion platform**: Gravwell centralizes massive volumes of logs from IT and OT systems. Their own platform infrastructure — ingestion pipelines, query engines, storage layers — needs monitoring that's separate from their product. **→ Infrastructure Monitoring + APM**
- **100%+ YoY growth post-Series A**: Fresh $15.4M funding means scaling infrastructure, hiring, and onboarding new customers. **→ Cloud Cost Management + Infrastructure Monitoring**
- **IT/OT convergence creates complex deployment**: Serving customers with both IT and OT systems means Gravwell's own deployment may span cloud and on-prem environments. **→ Infrastructure Monitoring**

#### Outreach Triggers
- **$15.4M Series A closed** (October 2025) — led by Two Bear Capital
- **100%+ YoY growth** driven by international and national demand
- **Expansion into AI agent activity auditing** — new use case, new infra

#### Target Contacts
| Persona | Title Target | Rationale |
|---------|-------------|-----------|
| CTO / Co-founder | CTO Kristopher Watts or Co-founder Corey Thuen | Platform architecture decisions |
| VP Engineering | Head of Engineering | Owns the data ingestion and query engine infrastructure |
| Head of DevOps | DevOps/Platform Lead | Managing the scaling infrastructure post-Series A |

#### Competitive Landscape
- They ARE a competitor in log analytics/SIEM — handle this delicately
- Likely use their own product for log management; may have Prometheus/Grafana for metrics
- **Positioning**: "We're not here to replace Gravwell's product — we're here to help Gravwell monitor the infrastructure that powers it." Focus on APM + Infra, not Logs/SIEM.

#### Suggested Outreach Angle
> "Gravwell's platform helps customers analyze their data — but who monitors Gravwell's platform? With 100%+ growth post-Series A, your own infrastructure reliability directly impacts customer experience. Datadog's APM and Infrastructure Monitoring give your engineering team visibility into ingestion pipeline performance and query engine health, so your platform stays fast as you scale."

---

### 14. Sidero Labs — siderolabs.com
**Fit Score: MEDIUM** | **Employees: ~30-50** | **Funding: $8.7M total**

#### Datadog Fit Hypothesis
- **Kubernetes infrastructure management platform**: Sidero Labs builds Talos Linux and Omni for managing Kubernetes clusters across bare metal, edge, and cloud. Monitoring the infrastructure that manages infrastructure is a natural fit. **→ Infrastructure Monitoring (Kubernetes) + APM**
- **Enterprise customers running mission-critical workloads**: Roche, Ubisoft, Nokia, Singapore Exchange — these are enterprises where Sidero's platform reliability is critical. **→ APM + Synthetics**
- **Edge computing expansion**: Talos Linux adoption in retail, factory automation, and robotics means distributed, hard-to-monitor infrastructure. **→ Infrastructure Monitoring**

#### Outreach Triggers
- **TalosCon 2025** — product roadmap expansion (application deployment, enterprise image factory)
- **VMware/Broadcom integration** (December 2025) — new enterprise use case
- **Enterprise customer wins** — Roche, Ubisoft, Nokia, Singapore Exchange
- **Active product development** — volume management, disk encryption, new cloud providers
- **$4M funding round** (October 2024) — recent but still driving growth

#### Target Contacts
| Persona | Title Target | Rationale |
|---------|-------------|-----------|
| CEO | CEO Steve Francis | Small company, CEO involved in all decisions |
| Head of Engineering | VP/Director of Engineering | Owns Talos Linux and Omni platform development |
| Head of Product | Product Lead | Roadmap expansion into app deployment needs observability |

#### Competitive Landscape
- Deep Kubernetes expertise suggests Prometheus/Grafana is the default monitoring stack
- May use their own Talos/Omni platform's built-in observability features
- **Positioning**: Datadog's Kubernetes monitoring is best-in-class and complements Talos Linux deployments; frame as "the observability layer for Talos-managed clusters"

#### Suggested Outreach Angle
> "As Talos Linux adoption grows across enterprises like Roche and Ubisoft, your customers need observability across the clusters Sidero manages. Datadog's Kubernetes monitoring is purpose-built for this — and integrating it into the Omni management experience could differentiate Sidero's platform while giving your own engineering team visibility into the Omni SaaS infrastructure."

---

### 15. Binarly — binarly.io
**Fit Score: MEDIUM** | **Employees: ~25-40** | **Funding: $14.1M total**

#### Datadog Fit Hypothesis
- **Cloud-hosted analysis platform scanning firmware at scale**: Binarly Transparency Platform processes firmware images across the Java ecosystem, YARA rules, and CVE databases. Analysis workloads are compute-intensive and bursty. **→ Infrastructure Monitoring + Cloud Cost Management**
- **Enterprise and device manufacturer customers**: Serving enterprises concerned about firmware supply chain security. Platform reliability and scan performance are key. **→ APM + Synthetics**
- **Growing security research profile**: DistrictCon 2026 presentations, CVE disclosures (Supermicro BMC vulnerabilities) — growing visibility means growing customer base. **→ APM + Log Management**

#### Outreach Triggers
- **Platform 3.5 release** — Java ecosystem support, YARA integration
- **DistrictCon 2026 presentation** — CVE-2025-12006/12007 Supermicro BMC vulnerabilities
- **Board advisor hires** — Rick Congdon (Cloudflare VP) and Chris Eng (AppSec veteran)
- **QuSecure strategic alliance** — post-quantum cryptography
- Active firmware vulnerability research gaining attention

#### Target Contacts
| Persona | Title Target | Rationale |
|---------|-------------|-----------|
| CEO / Co-founder | CEO Alex Matrosov | Founder-led, involved in all decisions |
| CTO / Co-founder | CTO Claudiu Teodorescu | Platform architecture and scaling |
| Head of Engineering | Engineering Lead | Analysis pipeline performance and reliability |
| New Board Advisor | Rick Congdon (ex-Cloudflare) | Strategic advisor with deep monitoring/infra experience |

#### Competitive Landscape
- Small, research-driven team likely using cloud-native tools and open-source monitoring
- **Positioning**: As Binarly scales its enterprise customer base and Platform 3.5 capabilities, a unified monitoring platform reduces operational overhead for a lean engineering team

#### Suggested Outreach Angle
> "As Binarly scales Platform 3.5 to scan firmware across the Java ecosystem and enterprise device fleets, your analysis infrastructure is handling increasingly complex workloads. Datadog gives your lean engineering team enterprise-grade visibility without the operational overhead of managing separate monitoring tools — so you can focus on finding vulnerabilities, not debugging your own infrastructure."

---

## Accounts Excluded

### Acquired Companies (removed per criteria)
| Company | Acquirer | Date | Deal Value |
|---------|----------|------|------------|
| Protect AI | Palo Alto Networks | Jul 2025 | ~$500M |
| Vulcan Cyber | Tenable | Feb 2025 | ~$150M |
| Traceable AI | Harness | Mar 2025 | Undisclosed |
| Pangea | CrowdStrike | Sep 2025 | $260M |
| CalypsoAI | F5 Networks | Sep 2025 | $180M |
| SlashNext | Varonis | Sep 2025 | ~$150M |
| PAIGE | Tempus AI | Aug 2025 | $81M |
| Datavolo | Snowflake | Nov 2024 | Undisclosed |
| EvolutionaryScale | CZ Biohub | Nov 2025 | Undisclosed |
| Stack Identity | JumpCloud | Jan 2025 | Undisclosed |
| Phylum | Veracode | Jan 2025 | Undisclosed |
| Guideline | Gusto | Nov 2025 | ~$600M |
| tvScientific | Pinterest | Dec 2025 | Undisclosed |
| Alcion | Veeam | Sep 2024 | Undisclosed |
| Airgap Networks | Zscaler | Apr 2024 | Undisclosed |
| Memora Health | Commure | Dec 2024 | Undisclosed |

### Direct Competitors (flagged, not primary targets)
| Company | Overlap | Notes |
|---------|---------|-------|
| Embrace Mobile | Mobile observability / RUM | Acquired SpeedCurve; directly competes with Datadog RUM |
| Kloudfuse | Observability platform | Direct Datadog competitor |
| OpenObserve | Log management / observability | Open-source Datadog alternative |
| Gravwell | SIEM / Log analytics | Included above with competitive caveat |

### No Qualifying News (past 12 months) or Below Medium Fit
The remaining ~550 accounts on the original list were either: (a) too small / early-stage with no recent signals, (b) in verticals with low Datadog fit (ad tech, marketing, content, etc.), (c) had no discoverable news in the past 12 months, or (d) scored below medium on Datadog product relevance.

---

## Research Gaps & Follow-Up Recommendations

| Area | Recommendation |
|------|---------------|
| **Torq tech stack** | Check BuiltWith and LinkedIn engineering profiles for current monitoring tools |
| **VGS job postings** | Search LinkedIn for SRE/DevOps/Platform roles — signals monitoring tool evaluation |
| **Hyperproof Oct 2025 deal** | PitchBook shows activity — may be additional funding; worth verifying |
| **ProjectDiscovery headcount** | Growing fast; check LinkedIn for recent engineering hires |
| **Airship incumbent tools** | Long-established company — likely has entrenched monitoring; discover before outreach |
| **Canvas Medical cloud provider** | Confirm AWS/GCP — affects which Datadog integrations to lead with |
| **Forward Networks new CRO** | Bobby Condon is a warm entry point — research his background and prior vendor preferences |

---

*Dashboard generated 2026-03-30. Next refresh recommended: 2026-04-06.*
