---
chapter_number: 9
title: Safe Agentic AI in Regulated Enterprises
published: false
---

As artificial intelligence (AI) becomes foundational to enterprise operations, the challenge for regulated organisations is not merely to harness its capabilities, but to do so within the confines of rigorous compliance frameworks. This chapter examines the implementation of agentic AI—systems capable of autonomous operation while maintaining transparency and accountability—within environments governed by strict standards such as ISO/IEC 42001 for AI ethics and ISO/IEC 27001 for information security management.

#### Introduction: AI's Role in Modern Governance

Artificial Intelligence has fundamentally altered the enterprise technology landscape, offering significant gains in efficiency and data synthesis. However, this capability introduces complex hurdles, particularly within UK Central Government, Regulated Financial Services, and other high-stakes sectors. These industries demand strict adherence to legal, ethical, and technical norms, making AI integration both a necessity and a significant architectural challenge. The objective is to ensure that AI enhances decision-making without compromising security, privacy, or regulatory standing.

#### Air-Gapped Inspection: Ensuring Compliance with Regulatory Standards

A prerequisite for integrating agentic AI in sensitive environments is the establishment of a robust air-gap. This involves the physical isolation of networks to ensure that sensitive data remains contained, thereby mitigating the risk of external breaches. For example, critical data residing in Configuration Management Databases (CMDBs) can be isolated using Hardware Security Modules (HSMs) and dedicated servers. By creating these isolated zones, organisations can protect high-value assets from unauthorised access while maintaining the integrity of their configuration data.

To achieve this, practices must align closely with established international standards. ISO/IEC 42001 provides the framework for managing and governing AI, with a specific focus on ethical considerations and transparency. Implementing this standard requires the establishment of clear policies regarding algorithmic fairness, explainability, and bias mitigation. Simultaneously, ISO/IEC 27001 dictates best practices for information security management, encompassing the definition of roles, responsibilities, and procedures for securing every facet of data handling, storage, and processing.

#### Integrating ISO/IEC 42001 and ISO/IEC 27001

The intersection of ISO/IEC 42001 and ISO/IEC 27001 provides a comprehensive framework for managing AI both ethically and securely. This integration is achieved through four key pillars:

1. Policy Alignment: Establishing a unified set of policies that cover both ethical AI use and information security ensures consistency across all departments. For instance, a policy might mandate regular audits of algorithms used in critical applications to identify biases and ensure legal compliance.

2. Data Protection Measures: ISO/IEC 27001 requires stringent measures to protect personal data under GDPR. In an AI-driven environment, this translates to encrypting sensitive data within CMDBs and enforcing robust authentication protocols when accessing such data through agentic AI systems.

3. Risk Management Framework: Both standards provide tools for proactive risk assessment and mitigation. By conducting periodic assessments focused on AI-specific vulnerabilities, organisations can address potential threats before they escalate.

4. Algorithmic Transparency: ISO/IEC 42001 emphasises the importance of transparency. This requires documenting every stage of the lifecycle—model training, validation, deployment, and ongoing monitoring. Transparent documentation builds stakeholder trust and simplifies the auditing process.

#### Building Trust with Security Teams

Securing buy-in from security teams is often the most significant hurdle when introducing complex technologies like AI. Security professionals are naturally cautious, shaped by past project failures and the constant pressure to defend against emerging threats. To earn their trust, the following strategies are essential:

1. Stakeholder Engagement: Involving security teams early in the development lifecycle allows them to understand the underlying design logic and the specific ways AI systems interact with existing infrastructure.

2. Pilot Programmes: Starting with low-risk initiatives allows for a 'proof of concept' that demonstrates value while limiting exposure. Feedback from these pilots informs subsequent iterations, building confidence and refining the approach.

3. Education and Training: Tailored training for security personnel can shift the perception of AI from a threat to a tool. Highlighting how AI can automate routine tasks—thereby freeing human resources to focus on high-level threat detection and response—is key to gaining their support.

4. Continuous Monitoring: Post-deployment, AI systems must be monitored for anomalies. Developing automated alert mechanisms that notify relevant parties immediately upon detecting unusual activity reassures security teams that necessary guardrails remain active.

#### Case Study: GOV.UK One Login

The GOV.UK One Login platform provides a practical example of these principles in action. To integrate agentic AI while upholding stringent security protocols, the following steps were taken:

1. Air-Gapped Infrastructure: Critical components were hosted in air-gapped environments, protected by HSMs and separate server clusters. This ensured that even if one segment were compromised, the entire system remained resilient.

2. ISO/IEC 42001 Compliance: Comprehensive policies were established covering algorithmic fairness, transparent decision-making, and continuous improvement cycles. These were subject to regular review by independent third-party auditors to ensure they met industry best practices.

3. Security Team Collaboration: Close partnership with the security team ensured that their requirements for specific security features were integrated into the risk mitigation strategy. This collaboration built mutual trust and ensured that concerns were addressed promptly.

4. Pilot Testing: Initial deployments focused on small-scale tests for user login verification and session management. The success of these tests provided the evidence needed to expand the scope, demonstrating tangible benefits while maintaining strict risk controls.

By aligning with regulatory standards and actively engaging with security teams, organisations can successfully integrate agentic AI into their operational landscapes. Success depends on a structured approach that prioritises safety, transparency, and stakeholder trust.