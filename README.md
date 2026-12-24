# Module 1 Assessment: Agent vs Workflow Decision Memo

**Project:** AI-Powered Customer Support Automation  
**Recommended Architecture:** AI Agent – Routing Pattern  
**Decision:** Use a controlled AI Agent with predefined workflows and human escalation.

### 1. Problem Description

An e-commerce company receives a large number of customer support requests every day, including order tracking, product returns, payment failures, refund requests, and general questions. Handling these requests manually takes time, increases operational costs, and can lead to delayed responses and inconsistent customer experiences.

The company needs an AI-powered solution that can understand customer questions, identify their requirements, and provide accurate responses quickly.

### 2. Recommended Solution

I recommend implementing an **AI Agent using the Routing pattern**.

The agent will analyze each customer request, identify its category, and route it to the appropriate process:

- Order Tracking – Retrieve order status.
- Return and Refund – Explain return policies and initiate eligible requests.
- Payment Support – Identify payment-related issues.
- General Support – Answer frequently asked questions.

For sensitive operations, such as issuing refunds or handling unusual complaints, the system will request human approval or transfer the conversation to a support representative.

### 3. Justification

| Factor | Justification |
|---|---|
| Complexity | Customer requests vary, so intelligent request classification and routing are useful. |
| Cost | Automation can reduce repetitive manual support work, although AI API usage adds costs. |
| Reliability | Predefined routes, approved knowledge sources, validation, and human escalation improve reliability. |
| Latency | Routing requests to specialized processes avoids unnecessary processing. |
| Scalability | The system can support increasing customer requests by scaling its services. |
| Operational Risk | Human approval, access controls, logging, and fallback handling reduce the risk of incorrect actions. |

A simple fixed workflow is suitable for predictable questions. However, an AI Agent is more suitable when customer requests vary and require decisions about which process to follow.

### 4. Architecture Pattern

**Selected Pattern: Routing**

The Routing pattern is appropriate because the system must identify the customer's intent and direct the request to the correct specialized process.

**Execution flow:**

1. Customer submits a question.
2. AI analyzes and classifies the request.
3. The routing component selects the appropriate support process.
4. The selected process retrieves information or performs an approved action.
5. AI generates a response for the customer.
6. If the request is unclear or sensitive, it is escalated to a human representative.

### 5. Success Metrics

The project will be evaluated using these proposed targets:

- **Response Time:** 80% of routine queries answered within 5 seconds.
- **Intent Classification Accuracy:** At least 90%.
- **Resolution Rate:** At least 75% of eligible routine queries resolved without human intervention.
- **Customer Satisfaction:** Average rating of at least 4 out of 5.
- **Human Escalation:** Track escalation rates and reasons for improvement.
- **Operational Cost:** Reduce average cost per eligible support request by 20%.

### Conclusion

A controlled AI Agent using the Routing pattern is recommended for customer support automation because it can understand different customer requests and direct them to suitable processes. Combining AI-based routing with predefined workflows and human approval provides a balance of flexibility, reliability, cost control, and scalability.
