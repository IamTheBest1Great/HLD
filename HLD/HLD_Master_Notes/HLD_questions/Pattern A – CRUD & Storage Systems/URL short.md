# **Design URL Shortener (TinyURL) – HLD Interview Notes**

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

\#chatgpt-mermaid-\_r_nv\_{font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";font-size:16px;fill:rgb(237, 237, 237);}@keyframes edge-animation-frame{from{stroke-dashoffset:0;}}@keyframes dash{to{stroke-dashoffset:0;}}#chatgpt-mermaid-\_r_nv\_ .edge-animation-slow{stroke-dasharray:9,5!important;stroke-dashoffset:900;animation:dash 50s linear infinite;stroke-linecap:round;}#chatgpt-mermaid-\_r_nv\_ .edge-animation-fast{stroke-dasharray:9,5!important;stroke-dashoffset:900;animation:dash 20s linear infinite;stroke-linecap:round;}#chatgpt-mermaid-\_r_nv\_ .error-icon{fill:rgb(48, 48, 48);}#chatgpt-mermaid-\_r_nv\_ .error-text{fill:rgb(237, 237, 237);stroke:rgb(237, 237, 237);}#chatgpt-mermaid-\_r_nv\_ .edge-thickness-normal{stroke-width:1px;}#chatgpt-mermaid-\_r_nv\_ .edge-thickness-thick{stroke-width:3.5px;}#chatgpt-mermaid-\_r_nv\_ .edge-pattern-solid{stroke-dasharray:0;}#chatgpt-mermaid-\_r_nv\_ .edge-thickness-invisible{stroke-width:0;fill:none;}#chatgpt-mermaid-\_r_nv\_ .edge-pattern-dashed{stroke-dasharray:3;}#chatgpt-mermaid-\_r_nv\_ .edge-pattern-dotted{stroke-dasharray:2;}#chatgpt-mermaid-\_r_nv\_ .marker{fill:rgb(175, 175, 175);stroke:rgb(175, 175, 175);}#chatgpt-mermaid-\_r_nv\_ .marker.cross{stroke:rgb(175, 175, 175);}#chatgpt-mermaid-\_r_nv\_ svg{font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";font-size:16px;}#chatgpt-mermaid-\_r_nv\_ p{margin:0;}#chatgpt-mermaid-\_r_nv\_ .label{font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";color:rgb(237, 237, 237);}#chatgpt-mermaid-\_r_nv\_ .cluster-label text{fill:rgb(237, 237, 237);}#chatgpt-mermaid-\_r_nv\_ .cluster-label span{color:rgb(237, 237, 237);}#chatgpt-mermaid-\_r_nv\_ .cluster-label span p{background-color:transparent;}#chatgpt-mermaid-\_r_nv\_ .label text,#chatgpt-mermaid-\_r_nv\_ span{fill:rgb(237, 237, 237);color:rgb(237, 237, 237);}#chatgpt-mermaid-\_r_nv\_ .node rect,#chatgpt-mermaid-\_r_nv\_ .node circle,#chatgpt-mermaid-\_r_nv\_ .node ellipse,#chatgpt-mermaid-\_r_nv\_ .node polygon,#chatgpt-mermaid-\_r_nv\_ .node path{fill:rgb(19, 33, 54);stroke:rgb(31, 78, 148);stroke-width:1px;}#chatgpt-mermaid-\_r_nv\_ .rough-node .label text,#chatgpt-mermaid-\_r_nv\_ .node .label text,#chatgpt-mermaid-\_r_nv\_ .image-shape .label,#chatgpt-mermaid-\_r_nv\_ .icon-shape .label{text-anchor:middle;}#chatgpt-mermaid-\_r_nv\_ .node .katex path{fill:#000;stroke:#000;stroke-width:1px;}#chatgpt-mermaid-\_r_nv\_ .rough-node .label,#chatgpt-mermaid-\_r_nv\_ .node .label,#chatgpt-mermaid-\_r_nv\_ .image-shape .label,#chatgpt-mermaid-\_r_nv\_ .icon-shape .label{text-align:center;}#chatgpt-mermaid-\_r_nv\_ .node.clickable{cursor:pointer;}#chatgpt-mermaid-\_r_nv\_ .root .anchor path{fill:rgb(175, 175, 175)!important;stroke-width:0;stroke:rgb(175, 175, 175);}#chatgpt-mermaid-\_r_nv\_ .arrowheadPath{fill:rgb(175, 175, 175);}#chatgpt-mermaid-\_r_nv\_ .edgePath .path{stroke:rgb(175, 175, 175);stroke-width:1px;}#chatgpt-mermaid-\_r_nv\_ .flowchart-link{stroke:rgb(175, 175, 175);fill:none;}#chatgpt-mermaid-\_r_nv\_ .edgeLabel{background-color:rgb(14, 14, 14);text-align:center;}#chatgpt-mermaid-\_r_nv\_ .edgeLabel p{background-color:rgb(14, 14, 14);}#chatgpt-mermaid-\_r_nv\_ .edgeLabel rect{opacity:0.5;background-color:rgb(14, 14, 14);fill:rgb(14, 14, 14);}#chatgpt-mermaid-\_r_nv\_ .labelBkg{background-color:rgba(14, 14, 14, 0.5);}#chatgpt-mermaid-\_r_nv\_ .cluster rect{fill:rgb(48, 48, 48);stroke:rgba(255, 255, 255, 0.15);stroke-width:1px;}#chatgpt-mermaid-\_r_nv\_ .cluster text{fill:rgb(237, 237, 237);}#chatgpt-mermaid-\_r_nv\_ .cluster span{color:rgb(237, 237, 237);}#chatgpt-mermaid-\_r_nv\_ div.mermaidTooltip{position:absolute;text-align:center;max-width:200px;padding:2px;font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";font-size:12px;background:rgb(48, 48, 48);border:1px solid rgba(255, 255, 255, 0.15);border-radius:2px;pointer-events:none;z-index:100;}#chatgpt-mermaid-\_r_nv\_ .flowchartTitleText{text-anchor:middle;font-size:18px;fill:rgb(237, 237, 237);}#chatgpt-mermaid-\_r_nv\_ rect.text{fill:none;stroke-width:0;}#chatgpt-mermaid-\_r_nv\_ .icon-shape,#chatgpt-mermaid-\_r_nv\_ .image-shape{background-color:rgb(14, 14, 14);text-align:center;}#chatgpt-mermaid-\_r_nv\_ .icon-shape p,#chatgpt-mermaid-\_r_nv\_ .image-shape p{background-color:rgb(14, 14, 14);padding:2px;}#chatgpt-mermaid-\_r_nv\_ .icon-shape .label rect,#chatgpt-mermaid-\_r_nv\_ .image-shape .label rect{opacity:0.5;background-color:rgb(14, 14, 14);fill:rgb(14, 14, 14);}#chatgpt-mermaid-\_r_nv\_ .label-icon{display:inline-block;height:1em;overflow:visible;vertical-align:-0.125em;}#chatgpt-mermaid-\_r_nv\_ .node .label-icon path{fill:currentColor;stroke:revert;stroke-width:revert;}#chatgpt-mermaid-\_r_nv\_ .node .neo-node{stroke:rgb(31, 78, 148);}#chatgpt-mermaid-\_r_nv\_ [data-look="neo"].node rect,#chatgpt-mermaid-\_r_nv\_ [data-look="neo"].cluster rect,#chatgpt-mermaid-\_r_nv\_ [data-look="neo"].node polygon{stroke:url(#chatgpt-mermaid-\_r_nv\_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-\_r_nv\_ [data-look="neo"].swimlane.cluster rect{filter:none;}#chatgpt-mermaid-\_r_nv\_ [data-look="neo"].node path{stroke:url(#chatgpt-mermaid-\_r_nv\_-gradient);stroke-width:1px;}#chatgpt-mermaid-\_r_nv\_ [data-look="neo"].node .outer-path{filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-\_r_nv\_ [data-look="neo"].node .neo-line path{stroke:rgb(31, 78, 148);filter:none;}#chatgpt-mermaid-\_r_nv\_ [data-look="neo"].node circle{stroke:url(#chatgpt-mermaid-\_r_nv\_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-\_r_nv\_ [data-look="neo"].node circle .state-start{fill:#000000;}#chatgpt-mermaid-\_r_nv\_ [data-look="neo"].icon-shape .icon{fill:url(#chatgpt-mermaid-\_r_nv\_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-\_r_nv\_ [data-look="neo"].icon-shape .icon-neo path{stroke:url(#chatgpt-mermaid-\_r_nv\_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-\_r_nv\_ .node text{font-size:14px;font-weight:600;letter-spacing:normal;fill:rgb(153, 206, 255);}#chatgpt-mermaid-\_r_nv\_ .edgeLabels text{font-size:13px;font-weight:600;letter-spacing:-0.08px;fill:rgb(153, 206, 255);}#chatgpt-mermaid-\_r_nv\_ .node tspan[font-weight="normal"],#chatgpt-mermaid-\_r_nv\_ .edgeLabels tspan[font-weight="normal"]{font-weight:600;}#chatgpt-mermaid-\_r_nv\_ .edgeLabel .label rect{opacity:1;rx:13px;ry:13px;fill:rgb(0, 14, 26);stroke:rgb(26, 62, 95);stroke-width:1px;}#chatgpt-mermaid-\_r_nv\_ .node rect,#chatgpt-mermaid-\_r_nv\_ .node circle,#chatgpt-mermaid-\_r_nv\_ .node ellipse,#chatgpt-mermaid-\_r_nv\_ .node polygon,#chatgpt-mermaid-\_r_nv\_ .node path{fill:rgb(0, 40, 77);stroke:rgba(255, 255, 255, 0.1);stroke-width:1px;}#chatgpt-mermaid-\_r_nv\_ .node rect{rx:16px;ry:16px;}#chatgpt-mermaid-\_r_nv\_ .mermaid-decision .label-container{fill:rgb(0, 14, 26);stroke:rgb(26, 62, 95);stroke-dasharray:2,2;}#chatgpt-mermaid-\_r_nv\_ .edgePaths .flowchart-link{stroke:rgb(175, 175, 175);stroke-width:1px;stroke-linecap:round;stroke-linejoin:round;}#chatgpt-mermaid-\_r_nv\_ .marker{fill:rgb(175, 175, 175);stroke:rgb(175, 175, 175);}#chatgpt-mermaid-\_r_nv\_ :root{--mermaid-font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";}ClientLoad BalancerLink ServiceRedirect ServicePostgreSQLRedisKafkaAnalytics WorkerAnalytics DBInvalidateCache Miss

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
