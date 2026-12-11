# **Design URL Shortener (TinyURL) – HLD Interview Notes**
# **URL Shortener – HLD Interview Questions (Sequential Order)**

If I were interviewing you for a **High-Level System Design (HLD)** round and asked you to design a URL shortener like TinyURL or Bitly, this is the sequence in which I would expect you to explain your solution.

I have organized the questions according to your uploaded notes, starting with requirement gathering and gradually moving toward production-level architecture. You should be able to explain the design independently, without waiting for the interviewer to ask every question.

## **1. Problem Understanding & Scope**

1. What is a URL shortener?
2. What problem does a URL shortener solve?
3. Can you explain its functionality with an example?
4. What is the scope of the system we are designing?

## **2. Requirement Gathering**

### **Functional requirements**

5. What are the core functional requirements?
6. Should the system support custom aliases?
7. Should short URLs support expiration?
8. Can users update or revoke their short URLs?
9. Should the system track click analytics?

### **Non-functional requirements**

10. What are the non-functional requirements?
11. What availability and latency targets should we maintain?
12. Is the system read-heavy or write-heavy?
13. Where do we require strong consistency versus eventual consistency?
14. What features are out of scope?

## **3. Back-of-the-Envelope Estimation**

15. What assumptions would you make about traffic and users?
16. How many read and write requests will the system receive daily?
17. What is the read-to-write ratio?
18. What are the average and peak queries per second (QPS)?
19. How much storage is required per URL record?
20. How much storage is required for one year?
21. How much additional storage is required for replication?
22. What is the estimated network bandwidth requirement?
23. How much cache memory is required?
24. How many application servers are required to handle peak traffic?

## **4. API Design**

25. What REST API endpoints would you design?
26. What would the URL creation request and response look like?
27. How would you design the redirection API?
28. How would you design the update, revoke and analytics APIs?
29. What HTTP status codes would you use in different scenarios?
30. How would you handle invalid URLs, duplicate aliases and expired URLs?

## **5. Database Design**

31. Which database would you choose — SQL or NoSQL — and why?
32. What would your database schema look like?
33. What would be the primary keys, foreign keys and constraints?
34. How would you maintain uniqueness for short URLs?
35. Which columns would you index and why?
36. Would you store URL mappings and click analytics in the same database?

## **6. High-Level Architecture (HLD)**

37. Can you draw the complete high-level architecture?
38. What are the major components and their responsibilities?
39. Why would you separate the Link Service and Redirect Service?
40. Where would you introduce a load balancer?
41. Where would you introduce Redis and Kafka, and why?

## **7. Data Flow & Communication Design**

42. Explain the end-to-end flow of creating a short URL.
43. Explain the end-to-end flow of redirecting a short URL.
44. What happens during a cache hit and a cache miss?
45. How would you handle URL updates and revocation?
46. How would you capture and process click analytics?
47. Which components communicate synchronously and asynchronously, and why?

## **8. Detailed Component Design (Deep Dive)**

48. How would you generate a unique short code?
49. Why would you choose Base62 encoding?
50. How would you determine the length of the short code?
51. How would you handle short-code collisions?
52. What happens when two users simultaneously request the same custom alias?
53. How would you implement URL expiration?
54. Why would you choose HTTP 302 instead of HTTP 301 redirection?
55. How would you implement cache invalidation?

## **9. Scalability & Performance Optimization**

56. How would you horizontally scale the application?
57. Which caching strategy would you use and why?
58. How would you reduce the load on the primary database?
59. When would you introduce database replication and sharding?
60. Which column would you select as the shard key?
61. How would you handle a viral URL receiving millions of requests?
62. Where would you introduce a Content Delivery Network (CDN)?

## **10. Consistency & Distributed Data Management**

63. How does the CAP theorem apply to this system?
64. How does the PACELC theorem apply to this system?
65. Which operations require strong consistency and which can tolerate eventual consistency?
66. How would you maintain consistency between Redis and PostgreSQL?
67. How would you handle replication lag?
68. How would you prevent expired or revoked URLs from being served from the cache?

## **11. Security & Privacy**

69. How would you implement authentication and authorization?
70. How would you implement distributed rate limiting?
71. How would you prevent malicious URLs and phishing attacks?
72. How would you prevent SQL injection and unauthorized URL modification?
73. How would you protect user data collected through click analytics?

## **12. Reliability & Fault Tolerance**

74. What happens if an application server goes down?
75. What happens if Redis goes down?
76. What happens if the primary database goes down?
77. What happens if Kafka or an analytics worker goes down?
78. How would you handle duplicate requests and ensure idempotency?
79. How would you implement retries, fallbacks and circuit breakers?
80. How would you eliminate single points of failure?
81. How would you implement backups and disaster recovery?

## **13. Observability & Monitoring**

82. What metrics would you monitor?
83. How would you implement centralized logging?
84. How would you implement distributed tracing?
85. How would you monitor cache hit rate, database performance and Kafka consumer lag?
86. How would you detect and investigate an increase in redirect latency?

## **14. Infrastructure & Deployment**

87. What technology stack would you choose and why?
88. How would you deploy the application in production?
89. How would you implement containerization and orchestration?
90. How would you configure automatic scaling?
91. When would you move from single-region to multi-region deployment?

## **15. Trade-offs & Cost Optimization**

92. Why would you choose PostgreSQL over NoSQL?
93. Why would you choose random Base62 codes over sequential IDs?
94. Why would you choose asynchronous analytics over synchronous analytics?
95. Would you start with a monolithic or microservices architecture?
96. How would you balance consistency, availability, latency and infrastructure cost?

## **16. Bottlenecks & Future Improvements**

97. What are the potential bottlenecks in your architecture?
98. How would you redesign the system if traffic increased by 100 times?
99. How would you optimize infrastructure and storage costs?
100. What future improvements would you introduce?

# **Recommended Interview Sequence**

You do not need to answer all 100 questions individually in an actual interview. They represent the complete preparation checklist based on your 16-section HLD notes. Some questions are additional follow-ups derived from the design decisions in those notes.

For a **45–60 minute HLD interview**, I would prioritize the following sequence:

01

Problem Understanding & Scope

2 min

02

Functional & Non-Functional Requirements

4 min

03

Back-of-the-Envelope Estimation

4 min

04

API Design

3 min

05

Database Design

4 min

06

High-Level Architecture

7 min

07

End-to-End Data Flow

5 min

08

Short-Code Generation & Deep Dive

5 min

09

Scalability & Performance

4 min

10

Distributed Data Consistency

3 min

11

Security & Privacy

2 min

12

Reliability & Fault Tolerance

3 min

13

Observability & Monitoring

1 min

14

Infrastructure & Deployment

1 min

15

Trade-offs & Cost Optimization

1 min

16

Bottlenecks & Future Improvements

1 min

**Total estimated duration**

**50 minutes**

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
