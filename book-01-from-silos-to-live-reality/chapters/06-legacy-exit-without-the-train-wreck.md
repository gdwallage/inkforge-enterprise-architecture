---
chapter_number: 6
title: Legacy Exit Without the Train Wreck
published: false
---

#### Introduction

Legacy systems often act as anchors in modern digital operations. Over time, these platforms become convoluted webs of outdated processes and incompatible components, making them expensive to maintain and difficult to decommission. Every organisation eventually hits this wall—whether triggered by regulatory pressure, technological obsolescence, or a simple need for better efficiency. Having worked across UK Central Government, regulated financial services, and global enterprises, I have seen firsthand how a structured transition can deliver significant improvements without the chaos of a rushed implementation.

#### Oracle EBS → SHARP: A Case Study in System Replacement

A prime example is the migration from Oracle E-Business Suite (EBS) to the Service Hosting And Resilience Platform (SHARP). SHARP was built as an evolution of EBS, designed to address its inherent limitations while providing a more resilient foundation for future growth. Here is how we approached the replacement:

##### Initial Assessment and Planning

The team began with a comprehensive assessment using our live CMDB and CSDM platforms to map critical business processes and identify dependencies across the estate. We established design authorities to ensure every component met the required standards before integration into the new system.

Our approach was methodical, breaking the project into manageable phases, each with clear objectives, deliverables, and risk management plans. By using AI-driven tools for predictive analytics, we could anticipate and mitigate issues proactively, allowing us to refine the transition plan iteratively and lower the overall risk profile.

##### Technology and Toolchain

SHARP adopted a microservices architecture, allowing for modular deployment and scaling—a stark contrast to the monolithic nature of EBS, which made updates cumbersome and resource-intensive. Our toolchain incorporated advanced DevOps practices, including continuous integration and continuous deployment (CI/CD), to ensure code changes were tested and deployed efficiently.

We also utilised cloud-native solutions where appropriate, leveraging hybrid Azure and AWS environments for dynamic resource allocation. This infrastructure allowed us to respond quickly to changing demands without overprovisioning.

##### Data Migration and Validation

Data integrity was the priority throughout the process. We used a robust validation framework to ensure that moving data from EBS to SHARP did not break operational continuity. The migration was performed incrementally, starting with pilot projects to validate processes on a subset of critical data. Once confirmed, these processes were scaled gradually to minimise user disruption.

Real-time monitoring provided visibility into the platform's health during the move; any anomalies were flagged immediately for swift intervention. Post-migration, we ran extensive testing to ensure all business functions operated seamlessly under the new system.

##### User Engagement and Change Management

Change management was vital to a smooth transition. We engaged end-users through workshops, training sessions, and dedicated support channels, tailoring materials based on direct feedback received during initial sessions. We formed user groups to capture concerns early and address them promptly.

A clear communication campaign kept stakeholders informed on progress and milestones, with regular town halls and webinars to build confidence and reinforce the benefits of the new system. This proactive buy-in significantly reduced resistance and improved adoption rates once the transition was complete.

#### GOV.UK One Login: Mandating Compliant Identity

Effective identity management is another pillar of successful legacy exits. A notable instance is the implementation of GOV.UK One Login, which standardises government digital identities across departments and agencies.

##### Background and Objectives

GOV.UK One Login aimed to create a secure, interoperable ecosystem where users could access multiple government services with a single set of credentials. This addressed the issues of fragmented identity silos and inconsistent authentication mechanisms. The goals were clear: enhance user experience, bolster security, and reduce administrative overhead.

##### Technical Implementation

We designed a federated identity model using open standards like SAML and OAuth. This allowed different government bodies to provide their own identity providers while maintaining seamless cross-domain authentication. Key technical choices included:

- **SAML for Single Sign-On:** Facilitated integration between disparate systems while following industry best practices.
- **OAuth for API Access Control:** Enabled secure access to APIs with granular, role-based permissions.
- **Identity Providers (IdPs):** We implemented custom IdP solutions tailored to specific departmental needs but fully interoperable with central GOV.UK services.

These technologies formed a resilient, scalable infrastructure capable of handling millions of daily logins.

##### Governance and Compliance

Compliance was foundational. We aligned the solution with GDPR, PECR, and other security frameworks. Robust governance ensured all identity management adhered to legal and policy requirements.

Design authorities oversaw compliance, enforcing strict data protection and privacy policies. Regular audits and penetration tests ensured the system remained resilient against emerging threats.

##### Impact and Outcomes

The introduction of GOV.UK One Login delivered several key outcomes:

- **Enhanced Security:** Reduced susceptibility to cyberattacks through centralised, stringent identity controls.
- **Improved User Experience:** Simplified login procedures for citizens and employees, increasing satisfaction.
- **Operational Efficiency:** Streamlined internal processes by removing redundant authentication across services.

#### Lessons Learned

These initiatives highlighted several key lessons:

1. **Iterative Planning and Execution**: Breaking large projects into manageable chunks improves risk mitigation and allows for continuous refinement.
2. **Technology Choice**: Selecting the right tech for current and future needs ensures long-term viability.
3. **User-Centricity**: Active engagement fosters acceptance and reduces friction during the change process.
4. **Robust Governance**: Clear roles and responsibilities maintain alignment with strategic and regulatory goals.
5. **Continuous Monitoring**: Real-time insights help identify and address performance issues early.

#### Conclusion

Replacing legacy systems requires a combination of meticulous planning, innovative technology, and strong governance. By following structured approaches and learning from past experiences, organisations can navigate these transitions without the typical disruption of major upgrades. Whether moving from traditional ERP suites to modern platforms or implementing unified identity solutions, success lies in the careful consideration of every step. With the right strategy, even the most daunting legacy exits can be transformed into opportunities for renewal and innovation.