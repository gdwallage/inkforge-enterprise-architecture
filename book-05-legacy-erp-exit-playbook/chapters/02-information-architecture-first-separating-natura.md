---
chapter_number: 2
title: "Information Architecture First: Separating Natural Person from Legal Entity"
published: false
---

In the intricate dance of replacing a legacy ERP system, one foundational step often gets overlooked until it’s too late—separating natural persons from legal entities within your data models. This separation isn’t just about data hygiene; it’s crucial for ensuring that your new enterprise resource planning (ERP) solution can scale effectively while maintaining compliance and operational efficiency. In this chapter, we explore why this distinction matters and how to achieve it without breaking the organisation.

#### The Problem with Blurred Boundaries

Imagine you’re trying to build a skyscraper on top of quicksand. Your foundation must be rock-solid before you start laying bricks. Similarly, when transforming a legacy ERP system into something more modern and flexible, separating the data domains for natural persons and legal entities ensures that your new architecture is robust and adaptable. A failure here could lead to integration nightmares, misaligned processes, and even regulatory breaches.

A common pitfall is having a single entity type in your database that represents both individual employees and the organization as a whole. This approach blurs critical distinctions between personal information and business operations. For instance, if an employee’s personal details are stored alongside financial transactions, reconciling them during cutover becomes exponentially more complex. Such blurred boundaries also make it difficult to apply different security controls and privacy policies correctly.

#### Why Separate Now?

Separating natural person and legal entity data early in the project lifecycle offers several advantages:

1. **Data Integrity**: Ensures accurate records and reduces the risk of data corruption or misuse.
2. **Compliance**: Facilitates adherence to stringent regulations like GDPR, which mandates clear distinctions between personal data and other types of sensitive information.
3. **Scalability**: Enables future growth without compromising performance or introducing complexity.
4. **Operational Efficiency**: Simplifies process design and automation, reducing manual effort and minimizing errors.
5. **Security**: Allows for more granular control over access rights, ensuring that sensitive personal data remains secure.

#### Designing the Data Model

To separate these two data domains effectively, start by defining distinct logical data models for each category. Consider the following steps:

1. **Identify Key Attributes**:
   - **Natural Persons**: Personal identifiers such as ID numbers, names, addresses, email, phone numbers, roles, and job functions.
   - **Legal Entities**: Organizational identifiers such as company name, registration number, location, legal status, and relevant contact points.

2. **Establish Clear Relationships**:
   - Link natural persons to their respective departments or roles within the organization using unique keys. Ensure these links remain consistent throughout the transition period.
   - Maintain separate tables or views for transactional data related to each entity type, ensuring they do not intersect unless explicitly required.

3. **Implement Segregation Rules**:
   - Define rules governing who can access what data based on their role or responsibility. Use role-based access control (RBAC) systems to enforce these rules consistently.
   - Integrate data lineage tools to track changes and ensure traceability, especially important in regulated environments where accountability is paramount.

#### Case Study: Central Government Transition

Consider a scenario where the UK Cabinet Office is transitioning its payroll system from a legacy mainframe to a cloud-native platform. Initially, they faced significant challenges due to insufficient segregation of personal and organizational data. Employees' personal details were mixed with departmental budgets and financial accounts, leading to confusion during reconciliation phases.

By implementing a dedicated natural person data model and integrating it seamlessly with the legal entity data model, the Cabinet Office achieved remarkable results. They were able to streamline payroll processing, enhance security around sensitive personal information, and meet all statutory requirements without causing disruption to ongoing operations.

#### Practical Steps for Implementation

Here are some practical steps to follow when designing and implementing your own segregated data models:

1. **Conduct a Thorough Audit**:
   - Assess existing databases to identify overlapping attributes and dependencies.
   - Document findings and create a detailed audit report highlighting areas needing immediate attention.

2. **Engage Stakeholders Early**:
   - Involve key stakeholders including HR, finance, legal, and IT teams from the outset.
   - Conduct workshops to gather insights and align expectations on data handling practices.

3. **Pilot the Changes**:
   - Test the new data model in a pilot environment to iron out any kinks.
   - Validate that the model works as expected under various scenarios, including edge cases.

4. **Refine and Iterate**:
   - Continuously refine the model based on feedback and lessons learned.
   - Regularly review and update the model to adapt to changing business needs.

#### Conclusion

Separating natural person data from legal entity data might seem like an incremental task compared to the broader ERP replacement initiative, but its impact cannot be overstated. It forms the bedrock upon which a successful migration rests. By prioritizing this aspect upfront, organizations can avoid costly mistakes, maintain compliance, and ensure long-term operational excellence.

Remember, the goal isn't simply to move to a new system; it's to transform how your organization operates, becoming leaner, more agile, and better equipped to handle the complexities of today’s digital landscape. With careful planning and execution, separating natural person from legal entity data sets the stage for a smooth and transformative journey.
