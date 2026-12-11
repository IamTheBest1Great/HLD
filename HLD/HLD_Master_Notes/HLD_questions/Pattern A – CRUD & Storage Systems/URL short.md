# **Design URL Shortener (TinyURL) – HLD Interview Notes**
# **URL Shortener – HLD Interview Structure**

In a system design interview, the discussion can be divided into three categories:

| Part       | Responsibility          | Description                                                      |
| ---------- | ----------------------- | ---------------------------------------------------------------- |
| **Part A** | Interviewer provides    | Problem statement, initial requirements and constraints          |
| **Part B** | You ask the interviewer | Requirement gathering, scope clarification and scale             |
| **Part C** | You answer and design   | Estimation, APIs, database, architecture, scaling and trade-offs |

# **Part A — What the Interviewer Will Provide**

## **A1. Problem Statement**

> Design a highly scalable URL shortening service like TinyURL or Bitly that converts long URLs into short URLs and redirects users to their original destinations.

## **A2. Information the Interviewer May Provide**

| Information             | Example                               |
| ----------------------- | ------------------------------------- |
| System to design        | URL Shortener                         |
| Core functionality      | Shorten and redirect URLs             |
| Expected scale          | 1 million daily active users          |
| Daily write requests    | 100,000 URLs                          |
| Daily read requests     | 10 million redirects                  |
| Availability target     | 99.9%                                 |
| Latency target          | p99 within 100 ms                     |
| Data retention          | 1 year                                |
| Additional requirements | Custom aliases, analytics, expiration |
| Geographical coverage   | Regional or global                    |

**Important:** The interviewer may only provide the problem statement. You are expected to identify missing requirements, ask relevant questions and make reasonable assumptions where necessary.

# **Part B — Questions You Will Ask the Interviewer**

Requirement gathering should ideally take **3–5 minutes**. Ask only questions whose answers significantly influence your architecture.

## **B1. Functional Requirements**

| No. | Question to ask the interviewer                                            | Purpose                              |
| --- | -------------------------------------------------------------------------- | ------------------------------------ |
| 1   | Apart from URL creation and redirection, should we support custom aliases? | Short-code generation and uniqueness |
| 2   | Should URLs support expiration, modification and deletion?                 | URL lifecycle and cache invalidation |
| 3   | Do we need to track click analytics?                                       | Asynchronous processing              |
| 4   | Do users need authentication, or can anonymous users create short URLs?    | Authentication and authorization     |

## **B2. Non-Functional Requirements**

| No. | Question to ask the interviewer                               | Purpose                         |
| --- | ------------------------------------------------------------- | ------------------------------- |
| 5   | How many new URLs and redirect requests are expected per day? | Traffic and capacity estimation |
| 6   | What are the expected availability and latency targets?       | Performance and reliability     |
| 7   | How long should we retain URL mappings?                       | Storage estimation              |
| 8   | Are we designing for a single region or a global audience?    | Infrastructure and deployment   |

## **B3. Confirm Requirements and Scope**

Based on the interviewer's answers, summarize the agreed requirements before proceeding.

### **Functional requirements**

- Create unique short URLs.
- Redirect users to original URLs.
- Support custom aliases.
- Support expiration, modification and revocation.
- Track basic click analytics.

### **Non-functional requirements**

- High availability: 99.9%.
- Low latency: p99 within 100 ms.
- Horizontal scalability.
- Data durability.
- Strong consistency for short-code uniqueness.
- Eventual consistency for analytics.

### **Out of scope**

- Custom domains.
- Advanced analytics.
- Bulk URL generation.

These are example requirements; finalize them based on the interviewer's response.

### **Time Allocation**

| Activity                             | Duration        |
| ------------------------------------ | --------------- |
| Functional requirement questions     | 1–2 minutes     |
| Non-functional requirement questions | 1–2 minutes     |
| Confirm requirements and scope       | 1 minute        |
| **Total**                            | **3–5 minutes** |

**Interview tip:** Do not ask questions whose answers have already been provided in the problem statement. For unspecified implementation details, make reasonable assumptions, communicate them to the interviewer and proceed.

# **Part C — Questions You Have to Answer**

These are the questions you should prepare to answer sequentially. Some should be addressed proactively, while others may come as follow-up questions from the interviewer.

## **C1. Problem Understanding & Requirements**

1. What is a URL shortener?
2. What problem does it solve?
3. Can you explain its functionality with an example?
4. What is the final scope of the system?
5. What are the agreed functional requirements?
6. What are the agreed non-functional requirements?
7. What features are out of scope?
8. Is the system read-heavy or write-heavy, and what are its implications?

**Expected deliverable:** Finalized requirements and assumptions.

## **C2. Back-of-the-Envelope Estimation**

1. What traffic assumptions are you making?
2. How many daily read requests will the system receive?
3. How many daily write requests will the system receive?
4. What is the read-to-write ratio?
5. What is the average read and write QPS?
6. What is the peak QPS?
7. How much storage is required per URL record?
8. How much storage is required annually?
9. How much additional storage is required for replication?
10. What is the estimated network bandwidth?
11. How much Redis cache memory is required?
12. How many application servers are required?

**Expected deliverable:** Capacity estimation table.

## **C3. API Design**

1. What REST API endpoints are required?
2. How would you design the URL creation API?
3. What would the request and response payloads look like?
4. How would you design the redirection API?
5. How would you design the URL update API?
6. How would you design the URL deletion and revocation API?
7. How would you design the analytics API?
8. What HTTP methods and status codes would you use?
9. How would you handle invalid URLs, duplicate aliases and expired URLs?
10. How would you handle duplicate API requests?

**Expected deliverable:** API endpoints, request/response examples and status codes.

## **C4. Database Design**

1. Would you choose SQL or NoSQL?
2. Why would you choose that particular database?
3. What tables or collections are required?
4. What would the database schema look like?
5. What are the primary keys and foreign keys?
6. What constraints are required?
7. How would you guarantee short-code uniqueness?
8. What are the relationships between entities?
9. Which columns would you index and why?
10. Would you store click analytics and URL mappings in the same database?

**Expected deliverable:** Database schema and entity relationships.

## **C5. High-Level Architecture**

1. Can you draw the high-level architecture?
2. What are the major components of the system?
3. What is the responsibility of each component?
4. Why do we need a load balancer?
5. Why would you separate Link Service and Redirect Service?
6. Where would you introduce Redis?
7. Where would you introduce Kafka?
8. Why do we need an Analytics Worker?
9. Why would we maintain a separate Analytics Database?
10. How do the different components communicate?

**Expected deliverable:** High-level architecture diagram.

\#chatgpt-mermaid-\_r_2dl\_{font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";font-size:16px;fill:rgb(237, 237, 237);}@keyframes edge-animation-frame{from{stroke-dashoffset:0;}}@keyframes dash{to{stroke-dashoffset:0;}}#chatgpt-mermaid-\_r_2dl\_ .edge-animation-slow{stroke-dasharray:9,5!important;stroke-dashoffset:900;animation:dash 50s linear infinite;stroke-linecap:round;}#chatgpt-mermaid-\_r_2dl\_ .edge-animation-fast{stroke-dasharray:9,5!important;stroke-dashoffset:900;animation:dash 20s linear infinite;stroke-linecap:round;}#chatgpt-mermaid-\_r_2dl\_ .error-icon{fill:rgb(48, 48, 48);}#chatgpt-mermaid-\_r_2dl\_ .error-text{fill:rgb(237, 237, 237);stroke:rgb(237, 237, 237);}#chatgpt-mermaid-\_r_2dl\_ .edge-thickness-normal{stroke-width:1px;}#chatgpt-mermaid-\_r_2dl\_ .edge-thickness-thick{stroke-width:3.5px;}#chatgpt-mermaid-\_r_2dl\_ .edge-pattern-solid{stroke-dasharray:0;}#chatgpt-mermaid-\_r_2dl\_ .edge-thickness-invisible{stroke-width:0;fill:none;}#chatgpt-mermaid-\_r_2dl\_ .edge-pattern-dashed{stroke-dasharray:3;}#chatgpt-mermaid-\_r_2dl\_ .edge-pattern-dotted{stroke-dasharray:2;}#chatgpt-mermaid-\_r_2dl\_ .marker{fill:rgb(175, 175, 175);stroke:rgb(175, 175, 175);}#chatgpt-mermaid-\_r_2dl\_ .marker.cross{stroke:rgb(175, 175, 175);}#chatgpt-mermaid-\_r_2dl\_ svg{font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";font-size:16px;}#chatgpt-mermaid-\_r_2dl\_ p{margin:0;}#chatgpt-mermaid-\_r_2dl\_ .label{font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";color:rgb(237, 237, 237);}#chatgpt-mermaid-\_r_2dl\_ .cluster-label text{fill:rgb(237, 237, 237);}#chatgpt-mermaid-\_r_2dl\_ .cluster-label span{color:rgb(237, 237, 237);}#chatgpt-mermaid-\_r_2dl\_ .cluster-label span p{background-color:transparent;}#chatgpt-mermaid-\_r_2dl\_ .label text,#chatgpt-mermaid-\_r_2dl\_ span{fill:rgb(237, 237, 237);color:rgb(237, 237, 237);}#chatgpt-mermaid-\_r_2dl\_ .node rect,#chatgpt-mermaid-\_r_2dl\_ .node circle,#chatgpt-mermaid-\_r_2dl\_ .node ellipse,#chatgpt-mermaid-\_r_2dl\_ .node polygon,#chatgpt-mermaid-\_r_2dl\_ .node path{fill:rgb(9, 23, 44);stroke:rgb(31, 78, 148);stroke-width:1px;}#chatgpt-mermaid-\_r_2dl\_ .rough-node .label text,#chatgpt-mermaid-\_r_2dl\_ .node .label text,#chatgpt-mermaid-\_r_2dl\_ .image-shape .label,#chatgpt-mermaid-\_r_2dl\_ .icon-shape .label{text-anchor:middle;}#chatgpt-mermaid-\_r_2dl\_ .node .katex path{fill:#000;stroke:#000;stroke-width:1px;}#chatgpt-mermaid-\_r_2dl\_ .rough-node .label,#chatgpt-mermaid-\_r_2dl\_ .node .label,#chatgpt-mermaid-\_r_2dl\_ .image-shape .label,#chatgpt-mermaid-\_r_2dl\_ .icon-shape .label{text-align:center;}#chatgpt-mermaid-\_r_2dl\_ .node.clickable{cursor:pointer;}#chatgpt-mermaid-\_r_2dl\_ .root .anchor path{fill:rgb(175, 175, 175)!important;stroke-width:0;stroke:rgb(175, 175, 175);}#chatgpt-mermaid-\_r_2dl\_ .arrowheadPath{fill:rgb(175, 175, 175);}#chatgpt-mermaid-\_r_2dl\_ .edgePath .path{stroke:rgb(175, 175, 175);stroke-width:1px;}#chatgpt-mermaid-\_r_2dl\_ .flowchart-link{stroke:rgb(175, 175, 175);fill:none;}#chatgpt-mermaid-\_r_2dl\_ .edgeLabel{background-color:rgb(0, 0, 0);text-align:center;}#chatgpt-mermaid-\_r_2dl\_ .edgeLabel p{background-color:rgb(0, 0, 0);}#chatgpt-mermaid-\_r_2dl\_ .edgeLabel rect{opacity:0.5;background-color:rgb(0, 0, 0);fill:rgb(0, 0, 0);}#chatgpt-mermaid-\_r_2dl\_ .labelBkg{background-color:rgba(0, 0, 0, 0.5);}#chatgpt-mermaid-\_r_2dl\_ .cluster rect{fill:rgb(48, 48, 48);stroke:rgba(255, 255, 255, 0.15);stroke-width:1px;}#chatgpt-mermaid-\_r_2dl\_ .cluster text{fill:rgb(237, 237, 237);}#chatgpt-mermaid-\_r_2dl\_ .cluster span{color:rgb(237, 237, 237);}#chatgpt-mermaid-\_r_2dl\_ div.mermaidTooltip{position:absolute;text-align:center;max-width:200px;padding:2px;font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";font-size:12px;background:rgb(48, 48, 48);border:1px solid rgba(255, 255, 255, 0.15);border-radius:2px;pointer-events:none;z-index:100;}#chatgpt-mermaid-\_r_2dl\_ .flowchartTitleText{text-anchor:middle;font-size:18px;fill:rgb(237, 237, 237);}#chatgpt-mermaid-\_r_2dl\_ rect.text{fill:none;stroke-width:0;}#chatgpt-mermaid-\_r_2dl\_ .icon-shape,#chatgpt-mermaid-\_r_2dl\_ .image-shape{background-color:rgb(0, 0, 0);text-align:center;}#chatgpt-mermaid-\_r_2dl\_ .icon-shape p,#chatgpt-mermaid-\_r_2dl\_ .image-shape p{background-color:rgb(0, 0, 0);padding:2px;}#chatgpt-mermaid-\_r_2dl\_ .icon-shape .label rect,#chatgpt-mermaid-\_r_2dl\_ .image-shape .label rect{opacity:0.5;background-color:rgb(0, 0, 0);fill:rgb(0, 0, 0);}#chatgpt-mermaid-\_r_2dl\_ .label-icon{display:inline-block;height:1em;overflow:visible;vertical-align:-0.125em;}#chatgpt-mermaid-\_r_2dl\_ .node .label-icon path{fill:currentColor;stroke:revert;stroke-width:revert;}#chatgpt-mermaid-\_r_2dl\_ .node .neo-node{stroke:rgb(31, 78, 148);}#chatgpt-mermaid-\_r_2dl\_ [data-look="neo"].node rect,#chatgpt-mermaid-\_r_2dl\_ [data-look="neo"].cluster rect,#chatgpt-mermaid-\_r_2dl\_ [data-look="neo"].node polygon{stroke:url(#chatgpt-mermaid-\_r_2dl\_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-\_r_2dl\_ [data-look="neo"].swimlane.cluster rect{filter:none;}#chatgpt-mermaid-\_r_2dl\_ [data-look="neo"].node path{stroke:url(#chatgpt-mermaid-\_r_2dl\_-gradient);stroke-width:1px;}#chatgpt-mermaid-\_r_2dl\_ [data-look="neo"].node .outer-path{filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-\_r_2dl\_ [data-look="neo"].node .neo-line path{stroke:rgb(31, 78, 148);filter:none;}#chatgpt-mermaid-\_r_2dl\_ [data-look="neo"].node circle{stroke:url(#chatgpt-mermaid-\_r_2dl\_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-\_r_2dl\_ [data-look="neo"].node circle .state-start{fill:#000000;}#chatgpt-mermaid-\_r_2dl\_ [data-look="neo"].icon-shape .icon{fill:url(#chatgpt-mermaid-\_r_2dl\_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-\_r_2dl\_ [data-look="neo"].icon-shape .icon-neo path{stroke:url(#chatgpt-mermaid-\_r_2dl\_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-\_r_2dl\_ .node text{font-size:14px;font-weight:600;letter-spacing:normal;fill:rgb(153, 206, 255);}#chatgpt-mermaid-\_r_2dl\_ .edgeLabels text{font-size:13px;font-weight:600;letter-spacing:-0.08px;fill:rgb(153, 206, 255);}#chatgpt-mermaid-\_r_2dl\_ .node tspan[font-weight="normal"],#chatgpt-mermaid-\_r_2dl\_ .edgeLabels tspan[font-weight="normal"]{font-weight:600;}#chatgpt-mermaid-\_r_2dl\_ .edgeLabel .label rect{opacity:1;rx:13px;ry:13px;fill:rgb(0, 14, 26);stroke:rgb(26, 62, 95);stroke-width:1px;}#chatgpt-mermaid-\_r_2dl\_ .node rect,#chatgpt-mermaid-\_r_2dl\_ .node circle,#chatgpt-mermaid-\_r_2dl\_ .node ellipse,#chatgpt-mermaid-\_r_2dl\_ .node polygon,#chatgpt-mermaid-\_r_2dl\_ .node path{fill:rgb(0, 40, 77);stroke:rgba(255, 255, 255, 0.1);stroke-width:1px;}#chatgpt-mermaid-\_r_2dl\_ .node rect{rx:16px;ry:16px;}#chatgpt-mermaid-\_r_2dl\_ .mermaid-decision .label-container{fill:rgb(0, 14, 26);stroke:rgb(26, 62, 95);stroke-dasharray:2,2;}#chatgpt-mermaid-\_r_2dl\_ .edgePaths .flowchart-link{stroke:rgb(175, 175, 175);stroke-width:1px;stroke-linecap:round;stroke-linejoin:round;}#chatgpt-mermaid-\_r_2dl\_ .marker{fill:rgb(175, 175, 175);stroke:rgb(175, 175, 175);}#chatgpt-mermaid-\_r_2dl\_ :root{--mermaid-font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";}ClientLoad BalancerLink ServiceRedirect ServicePostgreSQL PrimaryRedisRead ReplicaKafkaAnalytics WorkerAnalytics DBInvalidate CacheLookupCache MissReplicationEligible ReadsAsync Click Event

## **C6. Data Flow & Communication Design**

1. What happens when a user creates a short URL?
2. What happens when a user opens a short URL?
3. What happens during a cache hit?
4. What happens during a cache miss?
5. What happens when a user updates a short URL?
6. What happens when a user deletes a short URL?
7. What happens when a URL expires?
8. How are click events generated and processed?
9. Which operations are synchronous?
10. Which operations are asynchronous?
11. Why did you choose synchronous or asynchronous communication for each operation?

**Expected deliverable:** End-to-end request flows and sequence diagrams.

## **C7. Detailed Component Design — Core Deep Dive**

This is one of the most important sections specifically for the URL shortener interview.

### **Short-code generation**

1. How would you generate a unique short code?
2. What are the different short-code generation approaches?
3. Why would you choose Base62?
4. How would you determine the length of the short code?
5. How many unique combinations can be generated?
6. How would you handle collisions?
7. Why would you choose random codes instead of sequential IDs?
8. What happens when two users request the same custom alias simultaneously?

### **URL management and redirection**

9. How would you implement URL expiration?
10. How would you implement URL revocation?
11. How would you implement custom aliases?
12. What is the difference between HTTP 301 and HTTP 302?
13. Which redirect status would you choose and why?

### **Caching and analytics**

14. How would you implement cache invalidation?
15. How would you process click analytics asynchronously?
16. How would you prevent duplicate analytics events from being counted?

**Expected deliverable:** Core algorithms, business logic and concurrency handling.

## **C8. Scalability & Performance Optimization**

1. How would you horizontally scale the application?
2. When would you prefer vertical scaling?
3. Which load balancing algorithm would you choose?
4. Which caching strategy would you use?
5. Which cache eviction policy would you choose?
6. How would you determine the cache TTL?
7. How would you reduce database read traffic?
8. How would you implement database replication?
9. When would you introduce database sharding?
10. What would be the shard key?
11. How would you handle viral URLs and hot keys?
12. How would you prevent cache stampedes?
13. Where would you introduce a CDN?

**Expected deliverable:** Scalable architecture with performance optimizations.

## **C9. Consistency & Distributed Data Management**

1. How does the CAP theorem apply to this system?
2. How does the PACELC theorem apply to this system?
3. Which operations require strong consistency?
4. Which operations can tolerate eventual consistency?
5. How would you maintain consistency between Redis and PostgreSQL?
6. How would you handle database replication lag?
7. How would you handle concurrent URL creation?
8. How would you prevent stale or revoked URLs from being served?
9. How would you handle network partitions?

**Expected deliverable:** Consistency guarantees for individual system operations.

## **C10. Security & Privacy**

1. How would you implement authentication?
2. How would you implement authorization?
3. How would you implement distributed rate limiting?
4. How would you prevent malicious URL creation?
5. How would you prevent phishing and spam?
6. How would you validate URLs?
7. How would you prevent SQL injection?
8. How would you prevent unauthorized URL updates and deletion?
9. How would you protect user information and analytics data?

**Expected deliverable:** Security architecture and abuse-prevention mechanisms.

## **C11. Reliability & Fault Tolerance**

1. What happens if an application server crashes?
2. What happens if the load balancer fails?
3. What happens if Redis goes down?
4. What happens if the primary database goes down?
5. What happens if a database replica goes down?
6. What happens if Kafka goes down?
7. What happens if an Analytics Worker crashes?
8. How would you implement retries and exponential backoff?
9. How would you implement circuit breakers and fallbacks?
10. How would you ensure idempotency?
11. How would you eliminate single points of failure?
12. How would you implement backups and disaster recovery?

**Expected deliverable:** Failure scenarios and corresponding recovery strategies.

## **C12. Observability & Monitoring**

1. What system metrics would you monitor?
2. How would you implement centralized logging?
3. How would you implement distributed tracing?
4. How would you monitor API latency and error rates?
5. How would you monitor Redis cache hit rates?
6. How would you monitor database performance?
7. How would you monitor Kafka consumer lag?
8. How would you configure alerts?
9. How would you investigate an unexpected increase in redirect latency?

**Expected deliverable:** Monitoring, logging, tracing and alerting strategy.

## **C13. Infrastructure & Deployment**

1. What technology stack would you choose and why?
2. How would you deploy the application?
3. How would you use Docker?
4. Would you introduce Kubernetes?
5. How would you implement a CI/CD pipeline?
6. How would you configure automatic scaling?
7. Would you use single-region or multi-region deployment?
8. How would you handle deployment failures and rollbacks?

**Expected deliverable:** Production deployment architecture.

## **C14. Trade-offs & Cost Optimization**

1. SQL vs NoSQL — which would you choose and why?
2. Random Base62 codes vs sequential IDs — what are the trade-offs?
3. HTTP 301 vs HTTP 302 — what are the trade-offs?
4. Monolith vs microservices — which would you start with?
5. Synchronous vs asynchronous processing — where would you use each?
6. Strong vs eventual consistency — how would you decide?
7. Replication vs sharding — when would you introduce each?
8. How would you balance availability, latency, consistency and cost?
9. How would you avoid overengineering the system?

**Expected deliverable:** Justification of architectural decisions and their alternatives.

## **C15. Bottlenecks & Future Improvements**

1. What are the potential bottlenecks in your architecture?
2. What happens if traffic increases by 10 times?
3. What happens if traffic increases by 100 times?
4. How would you handle increasing database storage?
5. How would you handle extremely popular short URLs?
6. How would you optimize infrastructure costs?
7. What future improvements would you introduce?
8. How would you evolve the system from a small application to a globally distributed service?

**Expected deliverable:** Architecture evolution and future scaling strategy.

# **Complete Interview Flow — 60 Minutes**

A

Interviewer provides problem statement

1 min

B

You ask clarifying questions

5 min

C1

Finalize requirements and assumptions

2 min

C2

Back-of-the-envelope estimation

4 min

C3

API design

4 min

C4

Database design

4 min

C5

High-level architecture

6 min

C6

End-to-end data flow

5 min

C7

Detailed component design

8 min

C8

Scalability and performance

5 min

C9

Consistency and distributed data

3 min

C10

Security and privacy

2 min

C11

Reliability and fault tolerance

4 min

C12

Observability and monitoring

2 min

C13

Infrastructure and deployment

1 min

C14

Trade-offs and cost optimization

2 min

C15

Bottlenecks and future improvements

2 min

**Total duration**

**60 minutes**

The timings are suggested practice allocations, not fixed interview rules. The interviewer may spend most of the interview on a particular deep dive.

# **Final Interview Preparation Framework**

The same framework can be reused for almost any HLD problem, including WhatsApp, YouTube, Instagram, Uber, notification systems and distributed caching systems.

```
SYSTEM DESIGN INTERVIEW
│
├── PART A: Interviewer Provides
│   ├── Problem Statement
│   ├── Initial Requirements
│   └── Constraints (if provided)
│
├── PART B: You Ask (3–5 Minutes)
│   ├── Functional Requirements (4 Questions)
│   ├── Non-Functional Requirements (4 Questions)
│   └── Confirm Requirements and Scope
│
└── PART C: You Answer & Design
    │
    ├── 01. Problem Understanding & Requirements
    ├── 02. Back-of-the-Envelope Estimation
    ├── 03. API Design
    ├── 04. Database Design
    ├── 05. High-Level Architecture
    ├── 06. Data Flow & Communication
    ├── 07. Detailed Component Design
    ├── 08. Scalability & Performance
    ├── 09. Consistency & Distributed Data
    ├── 10. Security & Privacy
    ├── 11. Reliability & Fault Tolerance
    ├── 12. Observability & Monitoring
    ├── 13. Infrastructure & Deployment
    ├── 14. Trade-offs & Cost Optimization
    └── 15. Bottlenecks & Future Improvements
```

## **Remember During the Interview**

| Question          | Your responsibility                                |
| ----------------- | -------------------------------------------------- |
| **What?**         | Explain the component or technology you are using. |
| **Why?**          | Justify your architectural decision.               |
| **How?**          | Explain the implementation approach.               |
| **What if?**      | Explain failure scenarios and recovery mechanisms. |
| **Alternatives?** | Discuss alternative approaches and trade-offs.     |


## **Most Important Interview Deep Dives**

1\.

Short-code generation using Base62

2\.

Collision handling and concurrent alias creation

3\.

SQL vs NoSQL database selection

4\.

HTTP 301 vs HTTP 302 redirection

5\.

Redis caching and cache invalidation

6\.

End-to-end URL creation and redirection flows

7\.

Kafka-based asynchronous analytics

8\.

Database replication and sharding

9\.

Strong vs eventual consistency

10\.

Hot keys, viral URLs and failure handling

**Interview rule:** For every major architectural decision, be prepared to explain five things:

- **What** are you using?
- **Why** are you using it?
- **How** will you implement it?
- **What if** it fails?
- **What are the trade-offs** and alternatives?

This approach demonstrates system design understanding rather than simply memorizing an architecture diagram.
## **1. Problem Understanding & Scope**

Design a scalable URL shortening service that converts long URLs into unique short URLs and redirects users to the original destination.

**Example:**

- Original: `https://example.com/products/mobile/12345`
- Shortened: `https://tinyurl.com/aB3xY7pQ`

## **2. Requirement Gathering**

### **Functional Requirements**

- Generate unique short URLs.
- Redirect users to original URLs.
- Support custom aliases.
- Support URL expiration and revocation.
- Track click analytics.

### **Non-Functional Requirements**

- High availability: 99.9%.
- Low latency: p99 within 100 ms.
- Horizontal scalability.
- Data durability.
- Strong consistency for alias creation.
- Eventual consistency for eligible redirects.

### **Out of Scope**

Custom domains and detailed bot attribution.

## **3. Back-of-the-Envelope Estimation**

### **Assumptions**

| Parameter                  | Value     |
| -------------------------- | --------- |
| Daily active users         | 1 million |
| Redirects per user per day | 10        |
| New URLs per day           | 100,000   |
| Record size                | 700 bytes |
| Data retention             | 1 year    |
| Peak multiplier            | 5×        |
| Replication factor         | 3         |

### **Traffic Estimation**

| Parameter           | Calculation           | Result |
| ------------------- | --------------------- | ------ |
| Daily reads         | 1M × 10               | 10M    |
| Daily writes        | Given                 | 100K   |
| Average read QPS    | 10M / 86,400          | 116    |
| Average write QPS   | 100K / 86,400         | 1.16   |
| Read-to-write ratio | 10M / 100K            | 100:1  |
| Combined peak QPS   | Round up each QPS × 5 | 585    |

### **Storage Estimation**

| Parameter              | Calculation  | Result   |
| ---------------------- | ------------ | -------- |
| Daily storage          | 100K × 700 B | 70 MB    |
| Annual storage         | 70 MB × 365  | 25.55 GB |
| Replicated storage     | 25.55 × 3    | 76.65 GB |
| Including 30% overhead | 76.65 × 1.3  | \~100 GB |

### **Bandwidth Estimation**

| Parameter             | Result        |
| --------------------- | ------------- |
| Average read payload  | 1,000 bytes   |
| Average write payload | 700 bytes     |
| Average bandwidth     | \~116.55 KB/s |
| Peak bandwidth        | \~4.67 Mbps   |

### **Cache and Server Estimation**

| Parameter           | Calculation  | Result  |
| ------------------- | ------------ | ------- |
| Total URL records   | 100K × 365   | 36.5M   |
| Cached records      | 36.5M × 20%  | 7.3M    |
| Cache memory        | 7.3M × 200 B | 1.46 GB |
| Cache with overhead | 1.46 × 1.3   | \~2 GB  |
| Minimum servers     | ⌈585 / 200⌉  | 3       |
| With redundancy     | 3 + 1        | 4       |

## **4. API Design**

| Method | Endpoint                         | Purpose       | Status |
| ------ | -------------------------------- | ------------- | ------ |
| POST   | `/api/v1/links`                  | Create URL    | 201    |
| GET    | `/r/{code}`                      | Redirect      | 302    |
| GET    | `/api/v1/links/{code}`           | Get details   | 200    |
| PATCH  | `/api/v1/links/{code}`           | Update URL    | 200    |
| DELETE | `/api/v1/links/{code}`           | Revoke URL    | 204    |
| GET    | `/api/v1/links/{code}/analytics` | Get analytics | 200    |

**Create URL request:**

```
{
  "target_url": "https://example.com/products/123",
  "custom_alias": "product123",
  "expires_at": "2027-12-04T00:00:00Z"
}
```

**Response:**

```
{
  "code": "product123",
  "short_url": "https://tinyurl.com/r/product123"
}
```

**Important status codes:** 400 Invalid Input, 404 Not Found, 409 Alias Conflict, 410 Expired/Revoked, 429 Rate Limited, 503 Unavailable.

## **5. Database Design**

**Database selection:** PostgreSQL for durable URL mappings and unique constraints, Redis for caching, and a separate analytics store when required.

### **Table:&#x20;**`links`

| Column     | Data type | Constraint  |
| ---------- | --------- | ----------- |
| code       | VARCHAR   | Primary key |
| target_url | TEXT      | NOT NULL    |
| owner_id   | UUID      | Foreign key |
| created_at | TIMESTAMP | NOT NULL    |
| updated_at | TIMESTAMP | NOT NULL    |
| expires_at | TIMESTAMP | Nullable    |
| status     | VARCHAR   | NOT NULL    |
| version    | INTEGER   | NOT NULL    |

### **Table:&#x20;**`clicks`

| Column      | Data type | Constraint  |
| ----------- | --------- | ----------- |
| event_id    | UUID      | Primary key |
| code        | VARCHAR   | Foreign key |
| occurred_at | TIMESTAMP | NOT NULL    |

**Relationship:** One URL can have many click events.

**Indexes:** `code`, `(owner_id, created_at)`, `(code, occurred_at)` on clicks.

## **6. High-Level Architecture (HLD)**

<img width="1199" height="1312" alt="image" src="https://github.com/user-attachments/assets/5b255bc3-2b19-4af2-9cbc-0381cf2b11ff" />


| Component        | Responsibility                 |
| ---------------- | ------------------------------ |
| Load Balancer    | Distribute requests            |
| Link Service     | Create, update and revoke URLs |
| Redirect Service | Resolve short URLs             |
| PostgreSQL       | Permanent URL storage          |
| Redis            | Fast URL lookup                |
| Kafka            | Asynchronous click events      |
| Analytics Worker | Process click events           |
| Analytics DB     | Store analytics                |

## **7. Data Flow & Communication Design**

### **URL Creation**

\#chatgpt-mermaid-\_r_ob\_{font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";font-size:16px;fill:rgb(237, 237, 237);}@keyframes edge-animation-frame{from{stroke-dashoffset:0;}}@keyframes dash{to{stroke-dashoffset:0;}}#chatgpt-mermaid-\_r_ob\_ .edge-animation-slow{stroke-dasharray:9,5!important;stroke-dashoffset:900;animation:dash 50s linear infinite;stroke-linecap:round;}#chatgpt-mermaid-\_r_ob\_ .edge-animation-fast{stroke-dasharray:9,5!important;stroke-dashoffset:900;animation:dash 20s linear infinite;stroke-linecap:round;}#chatgpt-mermaid-\_r_ob\_ .error-icon{fill:rgb(48, 48, 48);}#chatgpt-mermaid-\_r_ob\_ .error-text{fill:rgb(237, 237, 237);stroke:rgb(237, 237, 237);}#chatgpt-mermaid-\_r_ob\_ .edge-thickness-normal{stroke-width:1px;}#chatgpt-mermaid-\_r_ob\_ .edge-thickness-thick{stroke-width:3.5px;}#chatgpt-mermaid-\_r_ob\_ .edge-pattern-solid{stroke-dasharray:0;}#chatgpt-mermaid-\_r_ob\_ .edge-thickness-invisible{stroke-width:0;fill:none;}#chatgpt-mermaid-\_r_ob\_ .edge-pattern-dashed{stroke-dasharray:3;}#chatgpt-mermaid-\_r_ob\_ .edge-pattern-dotted{stroke-dasharray:2;}#chatgpt-mermaid-\_r_ob\_ .marker{fill:rgb(175, 175, 175);stroke:rgb(175, 175, 175);}#chatgpt-mermaid-\_r_ob\_ .marker.cross{stroke:rgb(175, 175, 175);}#chatgpt-mermaid-\_r_ob\_ svg{font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";font-size:16px;}#chatgpt-mermaid-\_r_ob\_ p{margin:0;}#chatgpt-mermaid-\_r_ob\_ .label{font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";color:rgb(237, 237, 237);}#chatgpt-mermaid-\_r_ob\_ .cluster-label text{fill:rgb(237, 237, 237);}#chatgpt-mermaid-\_r_ob\_ .cluster-label span{color:rgb(237, 237, 237);}#chatgpt-mermaid-\_r_ob\_ .cluster-label span p{background-color:transparent;}#chatgpt-mermaid-\_r_ob\_ .label text,#chatgpt-mermaid-\_r_ob\_ span{fill:rgb(237, 237, 237);color:rgb(237, 237, 237);}#chatgpt-mermaid-\_r_ob\_ .node rect,#chatgpt-mermaid-\_r_ob\_ .node circle,#chatgpt-mermaid-\_r_ob\_ .node ellipse,#chatgpt-mermaid-\_r_ob\_ .node polygon,#chatgpt-mermaid-\_r_ob\_ .node path{fill:rgb(19, 33, 54);stroke:rgb(31, 78, 148);stroke-width:1px;}#chatgpt-mermaid-\_r_ob\_ .rough-node .label text,#chatgpt-mermaid-\_r_ob\_ .node .label text,#chatgpt-mermaid-\_r_ob\_ .image-shape .label,#chatgpt-mermaid-\_r_ob\_ .icon-shape .label{text-anchor:middle;}#chatgpt-mermaid-\_r_ob\_ .node .katex path{fill:#000;stroke:#000;stroke-width:1px;}#chatgpt-mermaid-\_r_ob\_ .rough-node .label,#chatgpt-mermaid-\_r_ob\_ .node .label,#chatgpt-mermaid-\_r_ob\_ .image-shape .label,#chatgpt-mermaid-\_r_ob\_ .icon-shape .label{text-align:center;}#chatgpt-mermaid-\_r_ob\_ .node.clickable{cursor:pointer;}#chatgpt-mermaid-\_r_ob\_ .root .anchor path{fill:rgb(175, 175, 175)!important;stroke-width:0;stroke:rgb(175, 175, 175);}#chatgpt-mermaid-\_r_ob\_ .arrowheadPath{fill:rgb(175, 175, 175);}#chatgpt-mermaid-\_r_ob\_ .edgePath .path{stroke:rgb(175, 175, 175);stroke-width:1px;}#chatgpt-mermaid-\_r_ob\_ .flowchart-link{stroke:rgb(175, 175, 175);fill:none;}#chatgpt-mermaid-\_r_ob\_ .edgeLabel{background-color:rgb(14, 14, 14);text-align:center;}#chatgpt-mermaid-\_r_ob\_ .edgeLabel p{background-color:rgb(14, 14, 14);}#chatgpt-mermaid-\_r_ob\_ .edgeLabel rect{opacity:0.5;background-color:rgb(14, 14, 14);fill:rgb(14, 14, 14);}#chatgpt-mermaid-\_r_ob\_ .labelBkg{background-color:rgba(14, 14, 14, 0.5);}#chatgpt-mermaid-\_r_ob\_ .cluster rect{fill:rgb(48, 48, 48);stroke:rgba(255, 255, 255, 0.15);stroke-width:1px;}#chatgpt-mermaid-\_r_ob\_ .cluster text{fill:rgb(237, 237, 237);}#chatgpt-mermaid-\_r_ob\_ .cluster span{color:rgb(237, 237, 237);}#chatgpt-mermaid-\_r_ob\_ div.mermaidTooltip{position:absolute;text-align:center;max-width:200px;padding:2px;font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";font-size:12px;background:rgb(48, 48, 48);border:1px solid rgba(255, 255, 255, 0.15);border-radius:2px;pointer-events:none;z-index:100;}#chatgpt-mermaid-\_r_ob\_ .flowchartTitleText{text-anchor:middle;font-size:18px;fill:rgb(237, 237, 237);}#chatgpt-mermaid-\_r_ob\_ rect.text{fill:none;stroke-width:0;}#chatgpt-mermaid-\_r_ob\_ .icon-shape,#chatgpt-mermaid-\_r_ob\_ .image-shape{background-color:rgb(14, 14, 14);text-align:center;}#chatgpt-mermaid-\_r_ob\_ .icon-shape p,#chatgpt-mermaid-\_r_ob\_ .image-shape p{background-color:rgb(14, 14, 14);padding:2px;}#chatgpt-mermaid-\_r_ob\_ .icon-shape .label rect,#chatgpt-mermaid-\_r_ob\_ .image-shape .label rect{opacity:0.5;background-color:rgb(14, 14, 14);fill:rgb(14, 14, 14);}#chatgpt-mermaid-\_r_ob\_ .label-icon{display:inline-block;height:1em;overflow:visible;vertical-align:-0.125em;}#chatgpt-mermaid-\_r_ob\_ .node .label-icon path{fill:currentColor;stroke:revert;stroke-width:revert;}#chatgpt-mermaid-\_r_ob\_ .node .neo-node{stroke:rgb(31, 78, 148);}#chatgpt-mermaid-\_r_ob\_ [data-look="neo"].node rect,#chatgpt-mermaid-\_r_ob\_ [data-look="neo"].cluster rect,#chatgpt-mermaid-\_r_ob\_ [data-look="neo"].node polygon{stroke:url(#chatgpt-mermaid-\_r_ob\_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-\_r_ob\_ [data-look="neo"].swimlane.cluster rect{filter:none;}#chatgpt-mermaid-\_r_ob\_ [data-look="neo"].node path{stroke:url(#chatgpt-mermaid-\_r_ob\_-gradient);stroke-width:1px;}#chatgpt-mermaid-\_r_ob\_ [data-look="neo"].node .outer-path{filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-\_r_ob\_ [data-look="neo"].node .neo-line path{stroke:rgb(31, 78, 148);filter:none;}#chatgpt-mermaid-\_r_ob\_ [data-look="neo"].node circle{stroke:url(#chatgpt-mermaid-\_r_ob\_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-\_r_ob\_ [data-look="neo"].node circle .state-start{fill:#000000;}#chatgpt-mermaid-\_r_ob\_ [data-look="neo"].icon-shape .icon{fill:url(#chatgpt-mermaid-\_r_ob\_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-\_r_ob\_ [data-look="neo"].icon-shape .icon-neo path{stroke:url(#chatgpt-mermaid-\_r_ob\_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-\_r_ob\_ .node text{font-size:14px;font-weight:600;letter-spacing:normal;fill:rgb(153, 206, 255);}#chatgpt-mermaid-\_r_ob\_ .edgeLabels text{font-size:13px;font-weight:600;letter-spacing:-0.08px;fill:rgb(153, 206, 255);}#chatgpt-mermaid-\_r_ob\_ .node tspan[font-weight="normal"],#chatgpt-mermaid-\_r_ob\_ .edgeLabels tspan[font-weight="normal"]{font-weight:600;}#chatgpt-mermaid-\_r_ob\_ .edgeLabel .label rect{opacity:1;rx:13px;ry:13px;fill:rgb(0, 14, 26);stroke:rgb(26, 62, 95);stroke-width:1px;}#chatgpt-mermaid-\_r_ob\_ .node rect,#chatgpt-mermaid-\_r_ob\_ .node circle,#chatgpt-mermaid-\_r_ob\_ .node ellipse,#chatgpt-mermaid-\_r_ob\_ .node polygon,#chatgpt-mermaid-\_r_ob\_ .node path{fill:rgb(0, 40, 77);stroke:rgba(255, 255, 255, 0.1);stroke-width:1px;}#chatgpt-mermaid-\_r_ob\_ .node rect{rx:16px;ry:16px;}#chatgpt-mermaid-\_r_ob\_ .mermaid-decision .label-container{fill:rgb(0, 14, 26);stroke:rgb(26, 62, 95);stroke-dasharray:2,2;}#chatgpt-mermaid-\_r_ob\_ .edgePaths .flowchart-link{stroke:rgb(175, 175, 175);stroke-width:1px;stroke-linecap:round;stroke-linejoin:round;}#chatgpt-mermaid-\_r_ob\_ .marker{fill:rgb(175, 175, 175);stroke:rgb(175, 175, 175);}#chatgpt-mermaid-\_r_ob\_ :root{--mermaid-font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";}Client RequestValidate URLGenerate Base62 CodeSave to PostgreSQLUpdate CacheReturn Short URL

### **URL Redirection**

\#chatgpt-mermaid-\_r_oc\_{font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";font-size:16px;fill:rgb(237, 237, 237);}@keyframes edge-animation-frame{from{stroke-dashoffset:0;}}@keyframes dash{to{stroke-dashoffset:0;}}#chatgpt-mermaid-\_r_oc\_ .edge-animation-slow{stroke-dasharray:9,5!important;stroke-dashoffset:900;animation:dash 50s linear infinite;stroke-linecap:round;}#chatgpt-mermaid-\_r_oc\_ .edge-animation-fast{stroke-dasharray:9,5!important;stroke-dashoffset:900;animation:dash 20s linear infinite;stroke-linecap:round;}#chatgpt-mermaid-\_r_oc\_ .error-icon{fill:rgb(48, 48, 48);}#chatgpt-mermaid-\_r_oc\_ .error-text{fill:rgb(237, 237, 237);stroke:rgb(237, 237, 237);}#chatgpt-mermaid-\_r_oc\_ .edge-thickness-normal{stroke-width:1px;}#chatgpt-mermaid-\_r_oc\_ .edge-thickness-thick{stroke-width:3.5px;}#chatgpt-mermaid-\_r_oc\_ .edge-pattern-solid{stroke-dasharray:0;}#chatgpt-mermaid-\_r_oc\_ .edge-thickness-invisible{stroke-width:0;fill:none;}#chatgpt-mermaid-\_r_oc\_ .edge-pattern-dashed{stroke-dasharray:3;}#chatgpt-mermaid-\_r_oc\_ .edge-pattern-dotted{stroke-dasharray:2;}#chatgpt-mermaid-\_r_oc\_ .marker{fill:rgb(175, 175, 175);stroke:rgb(175, 175, 175);}#chatgpt-mermaid-\_r_oc\_ .marker.cross{stroke:rgb(175, 175, 175);}#chatgpt-mermaid-\_r_oc\_ svg{font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";font-size:16px;}#chatgpt-mermaid-\_r_oc\_ p{margin:0;}#chatgpt-mermaid-\_r_oc\_ .label{font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";color:rgb(237, 237, 237);}#chatgpt-mermaid-\_r_oc\_ .cluster-label text{fill:rgb(237, 237, 237);}#chatgpt-mermaid-\_r_oc\_ .cluster-label span{color:rgb(237, 237, 237);}#chatgpt-mermaid-\_r_oc\_ .cluster-label span p{background-color:transparent;}#chatgpt-mermaid-\_r_oc\_ .label text,#chatgpt-mermaid-\_r_oc\_ span{fill:rgb(237, 237, 237);color:rgb(237, 237, 237);}#chatgpt-mermaid-\_r_oc\_ .node rect,#chatgpt-mermaid-\_r_oc\_ .node circle,#chatgpt-mermaid-\_r_oc\_ .node ellipse,#chatgpt-mermaid-\_r_oc\_ .node polygon,#chatgpt-mermaid-\_r_oc\_ .node path{fill:rgb(19, 33, 54);stroke:rgb(31, 78, 148);stroke-width:1px;}#chatgpt-mermaid-\_r_oc\_ .rough-node .label text,#chatgpt-mermaid-\_r_oc\_ .node .label text,#chatgpt-mermaid-\_r_oc\_ .image-shape .label,#chatgpt-mermaid-\_r_oc\_ .icon-shape .label{text-anchor:middle;}#chatgpt-mermaid-\_r_oc\_ .node .katex path{fill:#000;stroke:#000;stroke-width:1px;}#chatgpt-mermaid-\_r_oc\_ .rough-node .label,#chatgpt-mermaid-\_r_oc\_ .node .label,#chatgpt-mermaid-\_r_oc\_ .image-shape .label,#chatgpt-mermaid-\_r_oc\_ .icon-shape .label{text-align:center;}#chatgpt-mermaid-\_r_oc\_ .node.clickable{cursor:pointer;}#chatgpt-mermaid-\_r_oc\_ .root .anchor path{fill:rgb(175, 175, 175)!important;stroke-width:0;stroke:rgb(175, 175, 175);}#chatgpt-mermaid-\_r_oc\_ .arrowheadPath{fill:rgb(175, 175, 175);}#chatgpt-mermaid-\_r_oc\_ .edgePath .path{stroke:rgb(175, 175, 175);stroke-width:1px;}#chatgpt-mermaid-\_r_oc\_ .flowchart-link{stroke:rgb(175, 175, 175);fill:none;}#chatgpt-mermaid-\_r_oc\_ .edgeLabel{background-color:rgb(14, 14, 14);text-align:center;}#chatgpt-mermaid-\_r_oc\_ .edgeLabel p{background-color:rgb(14, 14, 14);}#chatgpt-mermaid-\_r_oc\_ .edgeLabel rect{opacity:0.5;background-color:rgb(14, 14, 14);fill:rgb(14, 14, 14);}#chatgpt-mermaid-\_r_oc\_ .labelBkg{background-color:rgba(14, 14, 14, 0.5);}#chatgpt-mermaid-\_r_oc\_ .cluster rect{fill:rgb(48, 48, 48);stroke:rgba(255, 255, 255, 0.15);stroke-width:1px;}#chatgpt-mermaid-\_r_oc\_ .cluster text{fill:rgb(237, 237, 237);}#chatgpt-mermaid-\_r_oc\_ .cluster span{color:rgb(237, 237, 237);}#chatgpt-mermaid-\_r_oc\_ div.mermaidTooltip{position:absolute;text-align:center;max-width:200px;padding:2px;font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";font-size:12px;background:rgb(48, 48, 48);border:1px solid rgba(255, 255, 255, 0.15);border-radius:2px;pointer-events:none;z-index:100;}#chatgpt-mermaid-\_r_oc\_ .flowchartTitleText{text-anchor:middle;font-size:18px;fill:rgb(237, 237, 237);}#chatgpt-mermaid-\_r_oc\_ rect.text{fill:none;stroke-width:0;}#chatgpt-mermaid-\_r_oc\_ .icon-shape,#chatgpt-mermaid-\_r_oc\_ .image-shape{background-color:rgb(14, 14, 14);text-align:center;}#chatgpt-mermaid-\_r_oc\_ .icon-shape p,#chatgpt-mermaid-\_r_oc\_ .image-shape p{background-color:rgb(14, 14, 14);padding:2px;}#chatgpt-mermaid-\_r_oc\_ .icon-shape .label rect,#chatgpt-mermaid-\_r_oc\_ .image-shape .label rect{opacity:0.5;background-color:rgb(14, 14, 14);fill:rgb(14, 14, 14);}#chatgpt-mermaid-\_r_oc\_ .label-icon{display:inline-block;height:1em;overflow:visible;vertical-align:-0.125em;}#chatgpt-mermaid-\_r_oc\_ .node .label-icon path{fill:currentColor;stroke:revert;stroke-width:revert;}#chatgpt-mermaid-\_r_oc\_ .node .neo-node{stroke:rgb(31, 78, 148);}#chatgpt-mermaid-\_r_oc\_ [data-look="neo"].node rect,#chatgpt-mermaid-\_r_oc\_ [data-look="neo"].cluster rect,#chatgpt-mermaid-\_r_oc\_ [data-look="neo"].node polygon{stroke:url(#chatgpt-mermaid-\_r_oc\_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-\_r_oc\_ [data-look="neo"].swimlane.cluster rect{filter:none;}#chatgpt-mermaid-\_r_oc\_ [data-look="neo"].node path{stroke:url(#chatgpt-mermaid-\_r_oc\_-gradient);stroke-width:1px;}#chatgpt-mermaid-\_r_oc\_ [data-look="neo"].node .outer-path{filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-\_r_oc\_ [data-look="neo"].node .neo-line path{stroke:rgb(31, 78, 148);filter:none;}#chatgpt-mermaid-\_r_oc\_ [data-look="neo"].node circle{stroke:url(#chatgpt-mermaid-\_r_oc\_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-\_r_oc\_ [data-look="neo"].node circle .state-start{fill:#000000;}#chatgpt-mermaid-\_r_oc\_ [data-look="neo"].icon-shape .icon{fill:url(#chatgpt-mermaid-\_r_oc\_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-\_r_oc\_ [data-look="neo"].icon-shape .icon-neo path{stroke:url(#chatgpt-mermaid-\_r_oc\_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-\_r_oc\_ .node text{font-size:14px;font-weight:600;letter-spacing:normal;fill:rgb(153, 206, 255);}#chatgpt-mermaid-\_r_oc\_ .edgeLabels text{font-size:13px;font-weight:600;letter-spacing:-0.08px;fill:rgb(153, 206, 255);}#chatgpt-mermaid-\_r_oc\_ .node tspan[font-weight="normal"],#chatgpt-mermaid-\_r_oc\_ .edgeLabels tspan[font-weight="normal"]{font-weight:600;}#chatgpt-mermaid-\_r_oc\_ .edgeLabel .label rect{opacity:1;rx:13px;ry:13px;fill:rgb(0, 14, 26);stroke:rgb(26, 62, 95);stroke-width:1px;}#chatgpt-mermaid-\_r_oc\_ .node rect,#chatgpt-mermaid-\_r_oc\_ .node circle,#chatgpt-mermaid-\_r_oc\_ .node ellipse,#chatgpt-mermaid-\_r_oc\_ .node polygon,#chatgpt-mermaid-\_r_oc\_ .node path{fill:rgb(0, 40, 77);stroke:rgba(255, 255, 255, 0.1);stroke-width:1px;}#chatgpt-mermaid-\_r_oc\_ .node rect{rx:16px;ry:16px;}#chatgpt-mermaid-\_r_oc\_ .mermaid-decision .label-container{fill:rgb(0, 14, 26);stroke:rgb(26, 62, 95);stroke-dasharray:2,2;}#chatgpt-mermaid-\_r_oc\_ .edgePaths .flowchart-link{stroke:rgb(175, 175, 175);stroke-width:1px;stroke-linecap:round;stroke-linejoin:round;}#chatgpt-mermaid-\_r_oc\_ .marker{fill:rgb(175, 175, 175);stroke:rgb(175, 175, 175);}#chatgpt-mermaid-\_r_oc\_ :root{--mermaid-font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";}Short URL RequestCheck RedisCache Hit?Validate Status and ExpiryFetch from PostgreSQLPopulate CacheActive?HTTP 302 Redirect404 or 410Emit Async Click EventYesNoYesNoYes

| Communication                | Type                     |
| ---------------------------- | ------------------------ |
| Client → Services            | HTTPS/REST               |
| Services → PostgreSQL        | Synchronous              |
| Services → Redis             | Synchronous              |
| Redirect Service → Analytics | Asynchronous using Kafka |

## **8. Detailed Component Design**

| Component             | Implementation                       |
| --------------------- | ------------------------------------ |
| Short code generation | Generate 8 random Base62 characters  |
| Possible combinations | 62⁸ ≈ 218 trillion                   |
| Collision handling    | Unique constraint and retry          |
| Custom alias          | Atomic insert with unique constraint |
| Expiration            | Check expiry during every redirect   |
| Revocation            | Update database and invalidate cache |
| Redirect              | HTTP 302 with Location header        |
| Analytics             | Asynchronous click events            |
| Concurrency           | Atomic database operations           |

## **9. Scalability & Performance Optimization**

| Technique          | Purpose                                               |
| ------------------ | ----------------------------------------------------- |
| Load balancing     | Distribute incoming requests                          |
| Horizontal scaling | Add application servers                               |
| Vertical scaling   | Increase CPU and RAM                                  |
| Redis caching      | Reduce database queries                               |
| Read replicas      | Scale database reads where stale reads are acceptable |
| Sharding           | Partition data by short code when required            |
| CDN                | Cache eligible immutable redirects globally           |
| Kafka              | Decouple analytics processing                         |

Start with a simple architecture and introduce components as traffic and bottlenecks justify them.

## **10. Consistency & Distributed Data Management**

| Concept                 | Design decision                                                          |
| ----------------------- | ------------------------------------------------------------------------ |
| CAP – Redirects         | AP-oriented where stale redirects are acceptable                         |
| CAP – Alias creation    | CP-oriented to guarantee uniqueness                                      |
| PACELC                  | Prefer low latency for eligible reads and consistency for alias creation |
| Strong consistency      | Custom alias creation                                                    |
| Eventual consistency    | Eligible redirects and analytics                                         |
| Distributed concurrency | Atomic conditional insert                                                |
| Cache consistency       | TTL, invalidation and version checks                                     |

Expired or security-revoked links must not be served beyond the agreed revocation policy.

## **11. Security & Privacy**

| Technique             | Purpose                             |
| --------------------- | ----------------------------------- |
| JWT/OAuth             | Authenticate link owners            |
| Authorization         | Only owners can manage their URLs   |
| HTTPS                 | Encrypt communication               |
| Rate limiting         | Prevent excessive requests          |
| URL validation        | Allow valid HTTP/HTTPS destinations |
| Abuse detection       | Detect phishing and malicious URLs  |
| Parameterized queries | Prevent SQL injection               |
| Data retention policy | Protect user privacy                |

## **12. Reliability & Fault Tolerance**

| Failure scenario           | Solution                                                          |
| -------------------------- | ----------------------------------------------------------------- |
| Application server failure | Load balancer and redundant servers                               |
| Redis failure              | Rate-limited database fallback                                    |
| Database failure           | Replication and automatic failover                                |
| Kafka failure              | Bounded retries and durable handoff if analytics must not be lost |
| Duplicate requests         | Idempotency keys                                                  |
| Short code collision       | Generate another code                                             |
| Network partition          | Reject conflicting alias writes                                   |
| Data loss                  | Backups and point-in-time recovery                                |
| Single point of failure    | Redundant infrastructure                                          |

## **13. Observability & Monitoring**

| Component              | Tool / Metric                    |
| ---------------------- | -------------------------------- |
| Logging                | ELK Stack                        |
| Metrics                | Prometheus                       |
| Dashboards             | Grafana                          |
| Distributed tracing    | OpenTelemetry                    |
| Alerting               | Alertmanager                     |
| API monitoring         | QPS, error rate, p95/p99 latency |
| Redis monitoring       | Cache hit rate, memory usage     |
| Database monitoring    | Query latency, connections       |
| Kafka monitoring       | Consumer lag                     |
| Correctness monitoring | Collision rate, revocation lag   |

## **14. Infrastructure & Deployment**

| Component        | Technology example                                |
| ---------------- | ------------------------------------------------- |
| Backend          | Spring Boot / Node.js                             |
| Containerization | Docker                                            |
| Orchestration    | Kubernetes, when justified                        |
| Load Balancer    | Nginx / AWS ALB                                   |
| Database         | PostgreSQL                                        |
| Cache            | Redis                                             |
| Message Broker   | Kafka                                             |
| CI/CD            | GitHub Actions                                    |
| Auto-scaling     | Kubernetes HPA / Cloud auto-scaling               |
| Deployment       | Single-region initially, multi-region if required |

## **15. Trade-offs & Cost Optimization**

| Decision                        | Trade-off                                                   |
| ------------------------------- | ----------------------------------------------------------- |
| SQL vs NoSQL                    | Transactional guarantees vs distributed scaling flexibility |
| Random Base62 vs sequential IDs | Collision retries vs predictable codes                      |
| HTTP 301 vs 302                 | Permanent caching vs flexible redirects                     |
| Strong vs eventual consistency  | Correctness guarantees vs availability and latency          |
| Synchronous vs asynchronous     | Immediate confirmation vs reduced response latency          |
| Monolith vs microservices       | Simplicity vs independent scaling                           |
| Larger cache vs smaller cache   | Faster reads vs memory cost                                 |
| Replication                     | Availability vs infrastructure cost                         |

## **16. Bottlenecks & Future Improvements**

| Bottleneck                        | Solution                               |
| --------------------------------- | -------------------------------------- |
| High database read traffic        | Redis and eligible read replicas       |
| Viral URLs (hot keys)             | Local caching and eligible CDN caching |
| Database storage growth           | Partitioning and sharding              |
| High analytics traffic            | Kafka and separate analytics storage   |
| Global network latency            | Multi-region deployment                |
| Cache failure causing DB overload | Rate limiting and circuit breakers     |
| Malicious URL creation            | Abuse detection and rate limiting      |
| Increasing infrastructure cost    | Auto-scaling and retention policies    |

**Note:** Traffic, storage, cache and server capacity figures are hypothetical interview assumptions. Storage estimates cover URL mappings only; analytics, backups and additional infrastructure must be estimated separately.
