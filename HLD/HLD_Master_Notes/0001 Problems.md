# **HLD: 240 Real-World Scenario-Based System Design Questions**

I've aligned these questions with the eight scaling patterns in your [HLD master notes — Scalability](https://github.com/IamTheBest1Great/HLD/blob/main/HLD/HLD_Master_Notes/02_Scalability.md?utm_source=chatgpt.com).

These are advanced system design problems where ordinary architectures start breaking because of exceptional traffic, sudden demand, resource contention, infrastructure failures, or strict consistency requirements.

All traffic numbers below are hypothetical interview constraints, not claims about actual production traffic.

## **Table of contents**

| Pattern | Category                                 | Questions |
| ------- | ---------------------------------------- | --------- |
| A       | CRUD & Storage Systems                   | 30        |
| B       | Feed / Timeline Systems                  | 30        |
| C       | Real-Time Systems                        | 30        |
| D       | Search Systems                           | 30        |
| E       | Geospatial & Location-Based Systems      | 30        |
| F       | Financial & Critical Consistency Systems | 30        |
| G       | Large-Scale Processing & Infrastructure  | 30        |
| H       | Collaborative & Infrastructure Utilities | 30        |
|         | **Total**                                | **240**   |

⭐ indicates particularly valuable problems for HLD interview preparation.

# **5.2 Pattern A — CRUD & Storage Systems**

**Core focus:** Read/write scaling, caching, sharding, inventory contention, object storage, replication and availability.

## **Flash sales and traffic spikes**

| ID    | Scenario                     | System design question                                                                                                              |
| ----- | ---------------------------- | ----------------------------------------------------------------------------------------------------------------------------------- |
| A01 ⭐ | Flipkart Big Billion Days    | Design a system that handles 10 million users arriving within five minutes of a sale opening.                                       |
| A02 ⭐ | iPhone flash sale            | 1 million customers attempt to purchase 1,000 available iPhones simultaneously. How do you prevent overselling?                     |
| A03   | Amazon Prime Day             | Product catalog traffic increases 100x while inventory changes every second. How do you scale both workloads independently?         |
| A04   | Midnight product launch      | Users continuously refresh a product page before launch. How do you protect the database and maintain fairness?                     |
| A05 ⭐ | IRCTC Tatkal booking         | 2 million users compete for a limited number of railway seats within one minute. Design the booking architecture.                   |
| A06   | Concert ticket launch        | Millions of fans try to book specific seats simultaneously. How do you handle temporary reservations, abandoned carts and timeouts? |
| A07   | Limited-edition sneaker drop | Bots generate 90% of incoming purchase requests. How do you ensure genuine customers get fair access?                               |
| A08   | Government exam results      | 20 million students check their results immediately after publication. How do you handle the read spike?                            |
| A09   | University admission portal  | Millions of students submit applications in the final 10 minutes before the deadline. How do you guarantee successful submissions?  |
| A10   | Vaccine booking portal       | Millions search for available appointment slots while availability changes continuously. How do you balance caching and accuracy?   |

## **Storage and viral content**

| ID    | Scenario                  | System design question                                                                                                                     |
| ----- | ------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------ |
| A11 ⭐ | Viral shortened URL       | A celebrity shares a shortened URL that receives 5 million redirects per second. How do you prevent a hot-key bottleneck?                  |
| A12   | Viral Pastebin document   | A leaked public document receives 50 million downloads within an hour. How do you protect the origin server?                               |
| A13   | Google Drive mass sharing | A folder containing 100 GB of files is shared with 10 million users. How do you scale downloads and permissions?                           |
| A14   | Dropbox upload storm      | 5 million users begin uploading large files after reconnecting to the internet. How do you manage upload concurrency?                      |
| A15   | Photo backup surge        | Millions of smartphones begin automatic cloud backups at midnight. How do you handle predictable write bursts?                             |
| A16   | Large resumable uploads   | Users upload 100 GB files over unreliable connections. How do you support retries without uploading the entire file again?                 |
| A17   | Duplicate file explosion  | A popular video is uploaded independently by 1 million users. How do you avoid storing unnecessary copies while preserving access control? |
| A18   | Mass data export          | 100,000 enterprise customers request complete account exports simultaneously. How do you avoid affecting regular traffic?                  |
| A19   | Massive deletion requests | A company needs to delete 1 billion customer records and their associated files without downtime. How do you design the deletion workflow? |
| A20   | Cold archive retrieval    | Millions request previously archived documents during an audit. How do you manage retrieval latency, cost and availability?                |

## **Database, cache and infrastructure failures**

| ID    | Scenario                         | System design question                                                                                                                                  |
| ----- | -------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------- |
| A21 ⭐ | Redis cluster failure            | The entire catalog cache fails during Big Billion Days. How do you prevent the database from collapsing?                                                |
| A22 ⭐ | Cache stampede                   | Millions of requests arrive immediately after the expiration of a popular product's cache entry. How do you handle regeneration?                        |
| A23   | Hot database shard               | A single product accounts for 70% of all write requests. How would you redesign partitioning and inventory updates?                                     |
| A24   | Read replica lag                 | Customers continue seeing an item as available after it sells out. How do you handle stale reads without sending every request to the primary database? |
| A25   | Connection pool exhaustion       | Auto-scaling creates 500 application instances and exhausts database connections. How would you fix the architecture?                                   |
| A26   | Live database resharding         | A database reaches 100 TB and needs repartitioning without stopping reads or writes. How do you migrate safely?                                         |
| A27   | CDN cache purge                  | A mistaken global cache invalidation sends all traffic to the origin. How do you recover without triggering cascading failures?                         |
| A28   | Regional storage failure         | The primary object-storage region becomes unavailable during a global sale. How do you maintain access to essential files?                              |
| A29   | Noisy-neighbor tenant            | One enterprise tenant consumes 80% of shared database resources. How do you isolate it without migrating every tenant?                                  |
| A30 ⭐ | Zero-downtime database migration | How do you migrate billions of records from a monolithic database to distributed storage while maintaining correctness throughout the migration?        |

# **5.3 Pattern B — Feed / Timeline Systems**

**Core focus:** Fan-out, celebrity users, hot keys, feed precomputation, ranking, cache invalidation and eventual consistency.

## **Viral posts and celebrity activity**

| ID    | Scenario                   | System design question                                                                                                                           |
| ----- | -------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------ |
| B01 ⭐ | Viral tweet                | A tweet receives 100 million views, 10 million likes and 1 million replies within an hour. How do you scale the entire system?                   |
| B02 ⭐ | Celebrity tweet            | A user with 200 million followers publishes a tweet. How do you deliver it without generating 200 million synchronous writes?                    |
| B03   | Celebrity account creation | A famous personality joins a platform and gains 10 million followers in 30 minutes. How do you scale the follower graph?                         |
| B04   | World Cup winning moment   | Millions of users publish posts, images and reactions within the same 10 seconds. How do you process the burst?                                  |
| B05   | Viral Instagram reel       | A reel unexpectedly becomes globally popular and receives 500 million views in 24 hours. How do you handle video delivery and engagement events? |
| B06   | Breaking news              | Hundreds of thousands of accounts post about the same incident. How do you update recommendations and trending topics in near real time?         |
| B07   | Celebrity account deletion | A celebrity deletes their account and millions of cached timelines contain their posts. How do you remove the content?                           |
| B08   | Viral post correction      | A viral post is edited after being delivered to 50 million timelines. How do you propagate the changes?                                          |
| B09   | Mass reposts               | 5 million users repost the same tweet. How do you avoid excessive storage and duplicate timeline entries?                                        |
| B10   | Viral comment thread       | A single post receives 1 million comments per minute. How do you scale comment storage, ranking and moderation?                                  |

## **Feed generation and personalized ranking**

| ID    | Scenario                   | System design question                                                                                                                                   |
| ----- | -------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------- |
| B11 ⭐ | Fan-out overload           | Kafka consumers cannot keep up with timeline fan-out during a major event. How do you redesign the delivery strategy?                                    |
| B12   | Millions of inactive users | Only 10% of registered users open the platform daily. How do you avoid wasting resources generating feeds for inactive accounts?                         |
| B13   | Return after six months    | A user returns after six months and follows 10,000 accounts. How do you generate their first feed quickly?                                               |
| B14   | Follow-unfollow storm      | Millions of users simultaneously follow and unfollow controversial accounts. How do you maintain accurate timelines?                                     |
| B15   | Feed ranking outage        | The recommendation model becomes unavailable. How do you continue delivering acceptable personalized feeds?                                              |
| B16   | Real-time personalization  | A user watches three cooking videos and immediately expects relevant recommendations. How do you update personalization without expensive recomputation? |
| B17   | Multi-country timeline     | Users in 100 countries expect regionally relevant and personalized content. How do you partition and rank their feeds?                                   |
| B18   | Endless scrolling          | A user scrolls while thousands of new posts are inserted. How do you provide stable pagination without missing or duplicating posts?                     |
| B19   | New platform launch        | 10 million users sign up on day one without any interaction history. How do you generate useful initial feeds?                                           |
| B20   | Mixed content feed         | Posts, advertisements, live streams and recommendations originate from different services. How do you assemble a feed within 200 ms?                     |

## **Failures, consistency and abuse**

| ID    | Scenario                    | System design question                                                                                                                     |
| ----- | --------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------ |
| B21 ⭐ | Hot celebrity shard         | One celebrity's data overwhelms an entire database partition. How do you distribute that workload?                                         |
| B22   | Timeline cache failure      | Redis loses millions of precomputed timelines. How do you rebuild feeds without overloading databases?                                     |
| B23   | Duplicate event processing  | Kafka redelivers post-created events and duplicate posts appear in timelines. How do you maintain idempotency?                             |
| B24   | Feed ordering problems      | Delayed events cause old posts to appear above newer posts. How do you handle event time and ranking correctness?                          |
| B25   | Account blocking            | A user blocks another user whose posts are already present in multiple cached timelines. How do you enforce the block immediately?         |
| B26   | Private account conversion  | A public celebrity account becomes private. How do you revoke access to previously distributed content?                                    |
| B27   | Fake engagement attack      | Bot networks generate millions of likes to manipulate trending rankings. How do you protect the ranking pipeline?                          |
| B28   | Regional feed failure       | One region stops receiving new posts while others continue functioning. How do you maintain feed availability and recover missed events?   |
| B29   | Precomputed feed explosion  | Storing 1,000 posts for each of 500 million users becomes prohibitively expensive. How do you redesign feed storage?                       |
| B30 ⭐ | Multi-region social network | Design a global social platform that supports regional failures, viral traffic, celebrity fan-out and personalized feeds with low latency. |

# **5.4 Pattern C — Real-Time Systems**

**Core focus:** WebSockets, persistent connections, message ordering, presence, pub/sub, backpressure and low latency.

## **Messaging and mass communication**

| ID    | Scenario                         | System design question                                                                                                          |
| ----- | -------------------------------- | ------------------------------------------------------------------------------------------------------------------------------- |
| C01 ⭐ | New Year's Eve WhatsApp messages | 500 million users send messages around midnight. How do you handle the synchronized message burst?                              |
| C02 ⭐ | Massive group chat               | A group with 1 million members receives 10,000 messages per second. How do you scale message delivery?                          |
| C03   | WhatsApp forwards                | A message is forwarded to millions of users within minutes. How do you manage delivery and rate limiting?                       |
| C04   | Internet restoration             | 10 million offline users reconnect simultaneously and request missed messages. How do you handle the reconnection storm?        |
| C05   | Message ordering                 | Two users send thousands of messages while switching devices and networks. How do you preserve conversation ordering?           |
| C06   | Multi-device synchronization     | A user has five connected devices receiving messages. How do you synchronize read status, deletions and delivery receipts?      |
| C07   | Slack workspace overload         | A company with 500,000 employees communicates during an emergency. How do you scale channel messaging and notifications?        |
| C08   | Discord gaming event             | 5 million players join voice and text channels simultaneously. How do you allocate resources dynamically?                       |
| C09   | Emergency broadcast              | A government broadcasts an emergency message to 100 million devices within 30 seconds. How do you prioritize reliable delivery? |
| C10   | Live support system              | A service outage generates 1 million customer-support conversations. How do you handle chat routing and waiting queues?         |

## **Live streaming, gaming and auctions**

| ID    | Scenario                         | System design question                                                                                                                    |
| ----- | -------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------- |
| C11 ⭐ | IPL live streaming               | 50 million viewers watch a match simultaneously. How do you scale streaming, score updates and live interactions?                         |
| C12 ⭐ | YouTube Live comments            | A popular live stream receives 1 million comments per second. How do you ingest, moderate and display them?                               |
| C13   | Last-ball cricket thriller       | Millions request score updates within the same second. How do you broadcast one update efficiently?                                       |
| C14   | Live online auction              | 1 million participants bid on the same product during the final 10 seconds. How do you enforce bid ordering and deadlines?                |
| C15   | Multiplayer battle royale launch | 20 million players start matchmaking within five minutes. How do you scale matchmaking and game servers?                                  |
| C16   | Multiplayer server crash         | A game server crashes during a competitive match. How do you recover game state without unfair advantage?                                 |
| C17   | Global esports tournament        | Players across different continents require low-latency game interactions. How do you handle geographic latency and regional matchmaking? |
| C18   | Live poll                        | 100 million viewers vote within 15 seconds. How do you provide accurate near-real-time results?                                           |
| C19   | Live reaction system             | A streaming platform receives 10 million emoji reactions per second. How do you aggregate and broadcast them efficiently?                 |
| C20   | Global leaderboard               | Millions of players update their scores continuously during a tournament. How do you maintain real-time rankings?                         |

## **Persistent connections and failure recovery**

| ID    | Scenario                                | System design question                                                                                                                              |
| ----- | --------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------- |
| C21 ⭐ | WebSocket server failure                | A server holding 100,000 persistent connections crashes. How do you reconnect users without overwhelming surviving servers?                         |
| C22   | Slow consumer problem                   | Some connected clients cannot process messages at the rate they arrive. How do you prevent unbounded server memory growth?                          |
| C23   | Presence update storm                   | 100 million users switch online/offline status repeatedly. How do you reduce unnecessary writes and broadcasts?                                     |
| C24   | Rolling WebSocket deployment            | How do you deploy new code to thousands of WebSocket servers without disconnecting millions of clients simultaneously?                              |
| C25   | Message queue failure                   | The messaging broker becomes unavailable for five minutes. How do you continue accepting messages safely?                                           |
| C26   | Duplicate chat messages                 | Network retries produce duplicate message submissions and delivery events. How do you ensure each message appears once?                             |
| C27   | Network partition                       | Users in separate regions can communicate locally but cannot reach other regions. How do you manage synchronization after recovery?                 |
| C28   | Mobile network switching                | Millions of users switch between Wi-Fi and mobile data during calls or chats. How do you maintain session continuity?                               |
| C29   | Notification provider outage            | A push notification provider fails while 100 million notifications are pending. How do you retry without overwhelming the provider when it returns? |
| C30 ⭐ | Global real-time communication platform | Design a platform supporting 100 million concurrent connections, offline messaging, regional failover and durable message delivery.                 |

# **5.5 Pattern D — Search Systems**

**Core focus:** Inverted indexes, index sharding, query fan-out, indexing pipelines, ranking, autocomplete and hybrid retrieval.

## **Search traffic spikes**

| ID    | Scenario                          | System design question                                                                                                                         |
| ----- | --------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------- |
| D01 ⭐ | Google breaking-news search       | 100 million users search for the same breaking-news event in five minutes. How do you handle the concentrated search workload?                 |
| D02 ⭐ | Amazon Big Billion Day-style sale | Search traffic increases 100x and prices and inventory change every second. How do you return fast, accurate results?                          |
| D03   | Viral YouTube video               | Millions search for a newly uploaded video before it has been indexed. How do you reduce indexing delay?                                       |
| D04   | Trending search autocomplete      | A breaking event generates millions of identical incomplete search queries. How do you update suggestions in real time?                        |
| D05   | Exam preparation search           | Millions of students search for the same examination material the night before an exam. How do you handle the predictable traffic spike?       |
| D06   | Travel booking rush               | Flight and hotel searches increase 50x during a holiday sale while prices continuously change. How do you manage freshness and caching?        |
| D07   | Emergency information search      | Millions search for hospitals and shelters during a natural disaster. How do you prioritize reliable, updated information?                     |
| D08   | Job search surge                  | A major company announces layoffs and millions begin searching for jobs. How do you scale filtering, ranking and personalized recommendations? |
| D09   | Search-query bot attack           | Automated clients generate millions of unique queries per second to bypass the cache. How do you protect search infrastructure?                |
| D10   | Ticket discovery                  | Millions search for concert tickets while listings sell out rapidly. How do you avoid returning unavailable results?                           |

## **Indexing, sharding and ranking**

| ID    | Scenario                      | System design question                                                                                                                                |
| ----- | ----------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------- |
| D11 ⭐ | Hot search shard              | One trending keyword overloads the index shard containing that term. How do you redistribute the query workload?                                      |
| D12   | Billion-product index rebuild | A product index containing 1 billion documents must be rebuilt without interrupting search. How do you perform a zero-downtime reindex?               |
| D13   | Near-real-time search         | Newly published documents must become searchable within one second while the system ingests 100,000 documents per second. How do you design indexing? |
| D14   | Massive search fan-out        | Every query touches 1,000 shards and the slowest shard dominates response latency. How do you reduce tail latency?                                    |
| D15   | Multilingual search           | Design search across 100 languages, regional spellings and transliterated queries. How do you organize indexes and ranking?                           |
| D16   | Complex faceted search        | Users apply 20 filters over 500 million products. How do you calculate results and facet counts efficiently?                                          |
| D17   | Search personalization        | Two users issue the same query but require different results. How do you use caching without losing personalization?                                  |
| D18   | Autocomplete hot prefix       | A popular prefix receives 40% of all autocomplete traffic. How do you scale prefix-based retrieval?                                                   |
| D19   | Searchable video library      | How do you make 100 million hours of recorded video searchable by title, spoken words and visual content?                                             |
| D20   | Hybrid search at scale        | How do you combine keyword search and vector search across 1 billion documents while maintaining an acceptable latency budget?                        |

## **Freshness, security and failures**

| ID    | Scenario                    | System design question                                                                                                                                     |
| ----- | --------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------- |
| D21 ⭐ | Search index outage         | Half of the search shards are unavailable. How do you return useful partial results while recovering the failed shards?                                    |
| D22   | Stale product inventory     | Search displays thousands of products that have already sold out. How do you synchronize search indexes with inventory changes?                            |
| D23   | Search indexing backlog     | Indexing falls six hours behind because of a massive data ingestion event. How do you recover freshness without overwhelming search queries?               |
| D24   | Restricted document leakage | A user's access to confidential documents is revoked, but those documents still exist in the search index. How do you prevent leakage?                     |
| D25   | Mass document deletion      | A company requests the removal of 500 million documents from keyword and vector indexes. How do you ensure complete removal?                               |
| D26   | Ranking-service failure     | Machine-learning ranking times out for 40% of search requests. How do you provide graceful degradation?                                                    |
| D27   | Embedding model migration   | An existing vector index contains 500 million embeddings and needs a new model. How do you migrate without mixing incompatible vectors?                    |
| D28   | Search cache corruption     | Incorrect search results are cached and distributed globally. How do you invalidate the affected results without causing a cache stampede?                 |
| D29   | Enterprise RAG search spike | 1 million employees simultaneously query an enterprise knowledge system after a company announcement. How do you scale authorized retrieval and reranking? |
| D30 ⭐ | Global search engine        | Design search over 100 billion documents with fast indexing, regional availability, personalization and a 200 ms query-latency target.                     |

# **5.6 Pattern E — Geospatial & Location-Based Systems**

**Core focus:** Geospatial indexing, location updates, matching, dynamic hotspots, geographic partitioning and route computation.

## **Ride-hailing and mass events**

| ID    | Scenario                   | System design question                                                                                                                 |
| ----- | -------------------------- | -------------------------------------------------------------------------------------------------------------------------------------- |
| E01 ⭐ | Uber after an IPL match    | 100,000 people simultaneously request rides from the same stadium. How do you match riders and drivers fairly and efficiently?         |
| E02 ⭐ | Airport arrival rush       | Thousands of passengers land within a short interval and request taxis from the same pickup zone. How do you manage supply and demand? |
| E03   | New Year's Eve rides       | Ride demand increases 50x across multiple cities at midnight. How do you handle geographic hotspots and dynamic pricing?               |
| E04   | Sudden rainfall            | Heavy rain causes ride requests to triple within two minutes. How do you reactively scale matching infrastructure?                     |
| E05   | Railway station congestion | Thousands of riders request pickups from nearly identical GPS coordinates. How do you identify accurate pickup zones?                  |
| E06   | Large music festival       | 500,000 attendees leave a venue with unreliable mobile connectivity. How do you maintain ride-booking availability?                    |
| E07   | Driver shortage            | Only 1,000 drivers are available for 100,000 simultaneous ride requests. How do you prioritize and allocate rides?                     |
| E08   | Cross-city movement        | Drivers continuously cross boundaries between geographic partitions. How do you avoid missing or duplicating driver availability?      |
| E09   | Mass cancellation          | A severe storm causes thousands of drivers and riders to cancel booked rides. How do you efficiently rematch remaining requests?       |
| E10   | Fake GPS locations         | Drivers manipulate GPS coordinates to gain access to high-demand areas. How do you detect unreliable location updates?                 |

## **Delivery, navigation and nearby services**

| ID    | Scenario                     | System design question                                                                                                                         |
| ----- | ---------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------- |
| E11 ⭐ | Swiggy during IPL final      | Food orders increase 40x within one city and concentrate around a few restaurants. How do you scale restaurant capacity and delivery matching? |
| E12   | Valentine's Day delivery     | Millions order food, flowers and gifts during the same three-hour window. How do you predict and allocate delivery capacity?                   |
| E13   | Quick-commerce flash sale    | A dark store receives 100,000 orders in five minutes. How do you coordinate inventory, picking and rider assignment?                           |
| E14   | Restaurant overload          | One restaurant receives 90% of orders in a geographic area. How do you enforce preparation capacity and realistic delivery estimates?          |
| E15   | Google Maps road closure     | A major highway closes unexpectedly and millions of drivers require alternative routes. How do you handle mass rerouting?                      |
| E16   | Live traffic surge           | 20 million devices continuously send location data to estimate traffic conditions. How do you aggregate updates efficiently?                   |
| E17   | Nearby friends at a festival | 1 million users request nearby-friend updates within a small area. How do you avoid overloading a single geographic partition?                 |
| E18   | Emergency ambulance dispatch | Thousands of emergency requests arrive after a natural disaster. How do you allocate ambulances based on urgency, location and availability?   |
| E19   | Evacuation navigation        | An entire city needs evacuation routes simultaneously. How do you avoid sending everyone along the same congested roads?                       |
| E20   | Global package tracking      | 100 million packages continuously report locations across multiple time zones and countries. How do you scale ingestion and location queries?  |

## **Geospatial failures and scaling**

| ID    | Scenario                     | System design question                                                                                                                 |
| ----- | ---------------------------- | -------------------------------------------------------------------------------------------------------------------------------------- |
| E21 ⭐ | Geohash hotspot              | 80% of city demand falls inside one geohash cell. How do you dynamically split or redistribute that cell?                              |
| E22   | Nearby search boundary issue | A driver is 50 metres away but belongs to another geohash partition. How do you ensure nearby searches include that driver?            |
| E23   | Stale driver location        | Redis contains a driver's location from five minutes ago. How do you avoid assigning that driver incorrectly?                          |
| E24   | GPS signal loss              | Drivers travel through tunnels where GPS is temporarily unavailable. How do you estimate location and maintain ride tracking?          |
| E25   | Duplicate driver assignment  | Multiple riders see the same driver as available and attempt to book simultaneously. How do you prevent conflicting assignments?       |
| E26   | Geographic region failure    | An entire region hosting driver-location services fails. How do you preserve active rides and matching availability?                   |
| E27   | Map tile cache failure       | Millions of map requests reach the origin because the CDN cache becomes unavailable. How do you protect map rendering services?        |
| E28   | Location ingestion overload  | 50 million devices send GPS updates every second. How do you control ingestion rates without losing meaningful movement information?   |
| E29   | Geographic repartitioning    | A new city grows from 10,000 to 10 million users. How do you repartition location data without interrupting active trips?              |
| E30 ⭐ | Global ride-hailing platform | Design Uber for 100 million active drivers and riders, including dynamic geographic hotspots, accurate matching and regional failures. |

# **5.7 Pattern F — Financial & Critical Consistency Systems**

**Core focus:** Strong consistency, idempotency, atomic transactions, reconciliation, concurrency control, distributed coordination and fault tolerance.

## **Payments, banking and wallets**

| ID    | Scenario                     | System design question                                                                                                                         |
| ----- | ---------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------- |
| F01 ⭐ | UPI during Diwali            | Payment traffic increases 100x, reaching 1 million transactions per second. How do you scale without losing or duplicating transactions?       |
| F02 ⭐ | Double payment               | A customer retries a payment after a timeout, although the first payment succeeded. How do you prevent double charging?                        |
| F03   | Big Billion Days checkout    | Millions of customers initiate payments simultaneously while payment gateways have limited throughput. How do you manage the workload?         |
| F04   | Bank server outage           | A customer's account is debited, but the recipient's bank becomes unavailable. How do you resolve the incomplete transaction?                  |
| F05 ⭐ | VIP wallet contention        | Millions transfer money to the same merchant wallet simultaneously. How do you avoid a hot-row bottleneck while preserving ledger correctness? |
| F06   | Salary processing day        | Millions of employees receive their salaries within minutes. How do you process bulk payments without blocking regular banking transactions?   |
| F07   | Cashback campaign            | 100 million transactions qualify for cashback. How do you calculate and credit rewards reliably without duplicating them?                      |
| F08   | Mass refunds                 | An online marketplace cancels 10 million orders after a pricing error. How do you process and track refunds?                                   |
| F09   | Payment provider failover    | The primary payment gateway times out. How do you switch to a secondary provider without charging customers twice?                             |
| F10   | Bank reconciliation mismatch | A daily reconciliation process identifies 100,000 discrepancies between internal records and external bank records. How do you resolve them?   |

## **Trading, inventory and resource contention**

| ID    | Scenario                       | System design question                                                                                                                             |
| ----- | ------------------------------ | -------------------------------------------------------------------------------------------------------------------------------------------------- |
| F11 ⭐ | Stock market opening           | Millions of buy and sell orders arrive at market opening. How do you preserve price-time priority and maintain low latency?                        |
| F12   | Stock market crash             | Trading traffic increases 50x within seconds and users repeatedly cancel orders. How do you maintain matching-engine correctness?                  |
| F13   | Cryptocurrency withdrawal rush | Millions attempt to withdraw funds simultaneously during a market panic. How do you ensure available balances are correct?                         |
| F14   | IPO subscription closing       | Millions of investors submit applications just before the deadline. How do you guarantee accurate reservations and prevent duplicate applications? |
| F15   | Dynamic airline reservations   | Multiple users attempt to purchase the last available flight seat through different booking providers. How do you prevent double booking?          |
| F16   | Global hotel inventory         | Hundreds of booking platforms share the same hotel-room inventory. How do you maintain accurate availability across providers?                     |
| F17   | Overspending wallet            | A user with ₹1,000 sends simultaneous ₹800 requests from two devices. How do you prevent both payments succeeding?                                 |
| F18   | Coupon budget exhaustion       | A promotional campaign has a ₹10 crore budget and millions redeem coupons simultaneously. How do you enforce the total budget?                     |
| F19   | Loyalty points race            | Users earn and redeem SeaMiles-style reward points simultaneously across multiple services. How do you maintain an accurate points ledger?         |
| F20   | Cross-currency transfers       | Millions of customers transfer funds while exchange rates change rapidly. How do you preserve the quoted rate and transaction correctness?         |

## **Distributed consistency and critical failures**

| ID    | Scenario                      | System design question                                                                                                                                       |
| ----- | ----------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| F21 ⭐ | Split-brain banking           | A network partition allows two database leaders to accept writes. How do you prevent conflicting financial transactions?                                     |
| F22   | Ledger database failover      | The primary database crashes after committing a transaction but before acknowledging it. How do you determine whether a retry is safe?                       |
| F23   | Duplicate payment webhooks    | A payment gateway sends the same success webhook 100 times. How do you ensure fulfillment and ledger updates happen only once?                               |
| F24   | Out-of-order webhooks         | A refund notification arrives before the payment-success notification. How do you maintain the correct transaction state?                                    |
| F25   | Distributed saga failure      | An order succeeds, inventory is reserved and payment fails. How do you compensate across services safely?                                                    |
| F26   | Cross-shard money transfer    | Two accounts reside on different database shards. How do you transfer funds without losing or creating money?                                                |
| F27   | Scheduled payment storm       | 50 million recurring subscriptions renew at midnight. How do you scale jobs while preventing duplicate charges?                                              |
| F28   | Distributed scheduler failure | A scheduler loses its leader while thousands of critical jobs are running. How do you recover without duplicate execution?                                   |
| F29   | Financial ledger corruption   | An incorrect deployment creates millions of invalid ledger entries. How do you recover balances while maintaining a complete audit history?                  |
| F30 ⭐ | Multi-region payment platform | Design a global payment system that remains highly available but never sacrifices transaction integrity or permits double spending during regional failures. |

# **5.8 Pattern G — Large-Scale Processing & Infrastructure**

**Core focus:** Event streaming, distributed processing, partitioning, backpressure, analytics, fault recovery, observability and storage tiers.

## **Analytics and event ingestion**

| ID    | Scenario                         | System design question                                                                                                                                  |
| ----- | -------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------- |
| G01 ⭐ | Big Billion Days clickstream     | 100 million shoppers generate 10 million analytics events per second. How do you ingest and process them without losing critical events?                |
| G02   | Viral website analytics          | A previously small website receives 500 million visits in an hour. How do you scale real-time analytics for that tenant?                                |
| G03   | Live business dashboard          | A marketplace needs revenue and order metrics updated every second during peak sales. How do you provide timely, deduplicated aggregates?               |
| G04   | IoT sensor storm                 | 100 million sensors send readings every second. How do you design ingestion, aggregation and long-term storage?                                         |
| G05   | Nationwide smart-meter reporting | Millions of smart meters upload usage data at midnight. How do you handle synchronized bursts?                                                          |
| G06   | Delayed mobile events            | Millions of offline devices upload one week's accumulated events after reconnecting. How do you process old and new events together?                    |
| G07   | Duplicate analytics events       | Client retries cause 20% of all incoming events to be duplicated. How do you produce accurate analytics?                                                |
| G08   | Real-time fraud analytics        | Millions of financial events must be analyzed within 100 ms while preserving access to historical transaction patterns. How do you design the pipeline? |
| G09   | Advertising impression tracking  | An advertising network processes 50 billion impressions daily. How do you calculate campaign counts and billing accurately?                             |
| G10   | Massive historical backfill      | A company needs to reprocess five years of analytics events while live ingestion continues. How do you isolate batch and real-time workloads?           |

## **Distributed logging and monitoring**

| ID    | Scenario                        | System design question                                                                                                                                     |
| ----- | ------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------- |
| G11 ⭐ | Production log explosion        | A faulty deployment increases log volume 100x across 10,000 servers. How do you prevent the logging infrastructure from collapsing?                        |
| G12   | Monitoring alert storm          | An outage triggers 1 million alerts within five minutes. How do you deduplicate and prioritize alerts?                                                     |
| G13   | High-cardinality metrics        | A developer adds user ID as a metrics label, generating billions of time series. How do you protect monitoring infrastructure?                             |
| G14   | Elasticsearch log hotspot       | All services write logs to the same time-based index during peak traffic. How do you distribute ingestion?                                                 |
| G15   | Distributed tracing overload    | A single customer request triggers 100 microservices. At peak traffic, tracing volume becomes enormous. How do you sample without losing important traces? |
| G16   | Global infrastructure dashboard | Thousands of clusters across 100 regions report metrics every second. How do you aggregate and query them efficiently?                                     |
| G17   | Monitoring system failure       | The monitoring system itself becomes unavailable during a critical production outage. How do you retain visibility and recover?                            |
| G18   | Log retention explosion         | A system generates 10 TB of logs per day and must retain seven years of selected records. How do you manage storage cost and retrieval?                    |
| G19   | Forensic investigation          | Engineers need to search petabytes of archived logs immediately after a security incident. How do you provide fast investigative access?                   |
| G20   | Tenant resource isolation       | One customer generates 90% of all observability data. How do you enforce quotas while retaining critical errors?                                           |

## **Message brokers and distributed processing**

| ID    | Scenario                             | System design question                                                                                                                               |
| ----- | ------------------------------------ | ---------------------------------------------------------------------------------------------------------------------------------------------------- |
| G21 ⭐ | Kafka consumer lag                   | Producers generate 1 million events per second, but consumers handle only 200,000. How do you recover while protecting downstream services?          |
| G22 ⭐ | Kafka hot partition                  | 80% of events belong to the same customer ID and land on one partition. How do you scale processing while preserving required ordering?              |
| G23   | Broker failure                       | A Kafka-like broker storing thousands of partitions crashes. How do you recover leaders and maintain durability?                                     |
| G24   | Consumer rebalance storm             | Thousands of consumers restart simultaneously during deployment. How do you prevent prolonged processing interruptions?                              |
| G25   | Poison message                       | A malformed event repeatedly crashes an entire processing pipeline. How do you isolate it and continue processing healthy events?                    |
| G26   | Schema evolution failure             | Producers deploy a new event schema that old consumers cannot process. How do you evolve schemas without disrupting the pipeline?                    |
| G27   | Stream-processing state recovery     | A worker containing 1 TB of processing state crashes. How do you restore its state quickly and avoid corrupting aggregates?                          |
| G28   | Multi-region event replication       | Events must be replicated between regions, but network bandwidth becomes constrained. How do you manage lag, durability and duplicate events?        |
| G29   | Downstream warehouse outage          | A data warehouse stops accepting writes for six hours. How do you buffer data and recover without losing events?                                     |
| G30 ⭐ | Kafka-like system at planetary scale | Design a distributed event broker handling 100 million events per second with replication, partition ordering, consumer groups and elastic capacity. |

# **5.9 Pattern H — Collaborative & Infrastructure Utilities**

**Core focus:** Concurrent editing, conflict resolution, distributed locks, consensus, ID generation, distributed coordination and crawling.

## **Collaborative editing and shared documents**

| ID    | Scenario                          | System design question                                                                                                                            |
| ----- | --------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------- |
| H01 ⭐ | Google Docs massive collaboration | 100,000 users open one public document and 5,000 edit it simultaneously. How do you maintain consistent document state?                           |
| H02   | Figma design workshop             | 10,000 designers collaborate on a single design containing millions of objects. How do you synchronize changes efficiently?                       |
| H03   | Offline document editing          | Thousands of users edit the same document offline for several hours. How do you merge conflicting changes after reconnection?                     |
| H04   | Same-word editing conflict        | Two users simultaneously modify the same word from separate regions. How do you reconcile their operations?                                       |
| H05   | Viral public whiteboard           | 1 million users open an interactive whiteboard during a live event. How do you scale read-only viewers and active editors separately?             |
| H06   | Large collaborative spreadsheet   | Thousands of users edit interconnected formula cells simultaneously. How do you recalculate affected dependencies consistently?                   |
| H07   | Collaboration server failure      | A server containing documents actively edited by thousands of users crashes. How do you recover without losing edits?                             |
| H08   | Document permission revocation    | An administrator revokes an active collaborator's permission while the user remains connected. How do you enforce the new restriction?            |
| H09   | Version history explosion         | A document receives 10 million edit operations in one month. How do you store history and support efficient version restoration?                  |
| H10   | Collaborative schema migration    | A collaborative editor changes its underlying operation format while millions of old clients remain connected. How do you maintain compatibility? |

## **Distributed locking and consensus**

| ID    | Scenario                    | System design question                                                                                                                                     |
| ----- | --------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------- |
| H11 ⭐ | Distributed lock contention | 100,000 workers attempt to acquire the same resource lock simultaneously. How do you ensure exclusivity and prevent overload?                              |
| H12 ⭐ | Expired lock holder         | A worker pauses because of garbage collection, its lock expires, and another worker acquires it. How do you prevent stale writes from the original worker? |
| H13   | Split-brain lock service    | A network partition splits a distributed locking cluster. How do you prevent both sides from granting the same lock?                                       |
| H14   | Lock-service leader failure | The leader crashes while processing a critical lock acquisition. How do you preserve correctness during election?                                          |
| H15   | Distributed deadlock        | Multiple services acquire overlapping resources in different orders. How do you prevent or detect distributed deadlocks?                                   |
| H16   | Lock retry storm            | A frequently used lock becomes unavailable and thousands of clients retry aggressively. How do you control contention?                                     |
| H17   | Configuration distribution  | A central configuration service updates settings for 1 million application instances. How do you distribute updates reliably?                              |
| H18   | Rate limiter hotspot        | Millions of requests share the same rate-limit key. How do you scale the rate limiter without losing enforcement accuracy?                                 |
| H19   | Service discovery failure   | Thousands of microservices depend on a service registry that becomes unavailable. How do you maintain communication during the outage?                     |
| H20   | Global feature flag rollout | A feature flag must be enabled for 100 million users within seconds and support immediate rollback. How do you design distribution and caching?            |

## **Unique IDs, crawlers and infrastructure utilities**

| ID    | Scenario                            | System design question                                                                                                                                                 |
| ----- | ----------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| H21 ⭐ | Distributed ID collision            | Thousands of services generate billions of IDs without coordination. How do you guarantee uniqueness?                                                                  |
| H22   | Snowflake clock rollback            | System clocks move backward across multiple ID-generator workers. How do you prevent duplicate IDs?                                                                    |
| H23   | Worker ID conflict                  | Two ID-generator instances accidentally receive the same worker ID. How do you prevent overlapping identifier generation?                                              |
| H24   | ID generation burst                 | A system exceeds its permitted sequence-number range within one millisecond. How do you preserve ID uniqueness and throughput?                                         |
| H25 ⭐ | Global web crawler                  | Design a crawler that processes 100 billion pages while respecting website rate limits and avoiding duplicate URLs.                                                    |
| H26   | Crawler trap                        | A website generates billions of dynamically linked URLs, causing a crawler to loop endlessly. How do you detect and control crawler traps?                             |
| H27   | Viral news recrawling               | Millions of news pages continuously update during a major event. How do you prioritize recrawling while maintaining crawl-budget limits?                               |
| H28   | Distributed deduplication failure   | Multiple crawler workers process the same URLs after a coordinator failure. How do you minimize redundant crawling?                                                    |
| H29   | Global cache service                | A distributed cache holding 100 TB must handle node failure, resharding and hot keys without causing mass cache misses. How do you design it?                          |
| H30 ⭐ | Distributed task execution platform | Design a system that executes 100 million scheduled and on-demand jobs daily with retries, leases, prioritization, worker failures and duplicate-execution protection. |

# **Top 24 must-practice HLD scenarios**

If you are preparing for interviews, I would prioritize these three problems from each category before attempting the complete question bank.

| Pattern | Priority 1                     | Priority 2                | Priority 3                   |
| ------- | ------------------------------ | ------------------------- | ---------------------------- |
| A       | A01 — Big Billion Days         | A05 — Tatkal booking      | A21 — Redis failure          |
| B       | B01 — Viral tweet              | B02 — Celebrity fan-out   | B11 — Fan-out overload       |
| C       | C01 — New Year's Eve messaging | C11 — IPL streaming       | C21 — WebSocket failure      |
| D       | D01 — Breaking-news search     | D11 — Hot search shard    | D14 — Search fan-out latency |
| E       | E01 — Uber stadium rush        | E11 — Swiggy IPL rush     | E21 — Geohash hotspot        |
| F       | F02 — Double payment           | F05 — Hot wallet          | F21 — Banking split-brain    |
| G       | G11 — Log explosion            | G21 — Kafka consumer lag  | G22 — Kafka hot partition    |
| H       | H01 — Massive collaboration    | H12 — Expired lock holder | H22 — Clock rollback         |

# **Common counter-questions for all 240 problems**

After designing the initial architecture for any of the above scenarios, challenge your design using these follow-up questions.

| Topic                | Interview counter-question                                                            |
| -------------------- | ------------------------------------------------------------------------------------- |
| Scalability          | What happens if traffic increases another 10x?                                        |
| Bottlenecks          | Which component breaks first, and how will you identify it?                           |
| Auto-scaling         | What happens if traffic grows faster than new servers can start?                      |
| Load balancing       | What if 90% of requests target the same resource?                                     |
| Database             | What if your primary database becomes unavailable?                                    |
| Sharding             | What if one shard receives 80% of traffic?                                            |
| Rebalancing          | Can you add database nodes without downtime?                                          |
| Caching              | What happens if the entire Redis cluster fails?                                       |
| Cache consistency    | How do you prevent stale values from violating business rules?                        |
| CDN                  | What happens when all edge caches expire simultaneously?                              |
| Replication          | How do you handle replica lag?                                                        |
| Consistency          | Which operations require strong consistency, and which tolerate eventual consistency? |
| Network partition    | What happens when two regions cannot communicate?                                     |
| Idempotency          | What if the same request is submitted 100 times?                                      |
| Event ordering       | What if events arrive out of order?                                                   |
| Message queues       | What happens if producers overwhelm consumers?                                        |
| Backpressure         | How do you stop overloaded downstream services from collapsing?                       |
| Retries              | How do you prevent retries from amplifying an outage?                                 |
| Data loss            | What are your RPO and RTO requirements?                                               |
| Failover             | How does another region take over production traffic?                                 |
| Latency              | Average latency is acceptable, but p99 latency is 10 seconds. What is wrong?          |
| Security             | What happens if 90% of traffic comes from malicious bots?                             |
| Deployment           | Can you deploy a new version during peak traffic?                                     |
| Migration            | Can you change the database architecture without interrupting users?                  |
| Observability        | Which metrics would reveal an impending system failure?                               |
| Cost                 | Can you reduce infrastructure cost by 50% without compromising critical requirements? |
| Graceful degradation | Which features would you disable first during an overload?                            |
| Disaster recovery    | How would you recover after losing an entire region?                                  |
| Multi-tenancy        | How do you prevent one customer from affecting everyone else?                         |
| Capacity planning    | How much infrastructure is needed to survive peak demand?                             |

# **How to approach these scenario-based HLD questions**

For each problem, follow this interview framework.

\#chatgpt-mermaid-\_r_o6\_{font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";font-size:16px;fill:rgb(237, 237, 237);}@keyframes edge-animation-frame{from{stroke-dashoffset:0;}}@keyframes dash{to{stroke-dashoffset:0;}}#chatgpt-mermaid-\_r_o6\_ .edge-animation-slow{stroke-dasharray:9,5!important;stroke-dashoffset:900;animation:dash 50s linear infinite;stroke-linecap:round;}#chatgpt-mermaid-\_r_o6\_ .edge-animation-fast{stroke-dasharray:9,5!important;stroke-dashoffset:900;animation:dash 20s linear infinite;stroke-linecap:round;}#chatgpt-mermaid-\_r_o6\_ .error-icon{fill:rgb(48, 48, 48);}#chatgpt-mermaid-\_r_o6\_ .error-text{fill:rgb(237, 237, 237);stroke:rgb(237, 237, 237);}#chatgpt-mermaid-\_r_o6\_ .edge-thickness-normal{stroke-width:1px;}#chatgpt-mermaid-\_r_o6\_ .edge-thickness-thick{stroke-width:3.5px;}#chatgpt-mermaid-\_r_o6\_ .edge-pattern-solid{stroke-dasharray:0;}#chatgpt-mermaid-\_r_o6\_ .edge-thickness-invisible{stroke-width:0;fill:none;}#chatgpt-mermaid-\_r_o6\_ .edge-pattern-dashed{stroke-dasharray:3;}#chatgpt-mermaid-\_r_o6\_ .edge-pattern-dotted{stroke-dasharray:2;}#chatgpt-mermaid-\_r_o6\_ .marker{fill:rgb(175, 175, 175);stroke:rgb(175, 175, 175);}#chatgpt-mermaid-\_r_o6\_ .marker.cross{stroke:rgb(175, 175, 175);}#chatgpt-mermaid-\_r_o6\_ svg{font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";font-size:16px;}#chatgpt-mermaid-\_r_o6\_ p{margin:0;}#chatgpt-mermaid-\_r_o6\_ .label{font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";color:rgb(237, 237, 237);}#chatgpt-mermaid-\_r_o6\_ .cluster-label text{fill:rgb(237, 237, 237);}#chatgpt-mermaid-\_r_o6\_ .cluster-label span{color:rgb(237, 237, 237);}#chatgpt-mermaid-\_r_o6\_ .cluster-label span p{background-color:transparent;}#chatgpt-mermaid-\_r_o6\_ .label text,#chatgpt-mermaid-\_r_o6\_ span{fill:rgb(237, 237, 237);color:rgb(237, 237, 237);}#chatgpt-mermaid-\_r_o6\_ .node rect,#chatgpt-mermaid-\_r_o6\_ .node circle,#chatgpt-mermaid-\_r_o6\_ .node ellipse,#chatgpt-mermaid-\_r_o6\_ .node polygon,#chatgpt-mermaid-\_r_o6\_ .node path{fill:rgb(19, 33, 54);stroke:rgb(31, 78, 148);stroke-width:1px;}#chatgpt-mermaid-\_r_o6\_ .rough-node .label text,#chatgpt-mermaid-\_r_o6\_ .node .label text,#chatgpt-mermaid-\_r_o6\_ .image-shape .label,#chatgpt-mermaid-\_r_o6\_ .icon-shape .label{text-anchor:middle;}#chatgpt-mermaid-\_r_o6\_ .node .katex path{fill:#000;stroke:#000;stroke-width:1px;}#chatgpt-mermaid-\_r_o6\_ .rough-node .label,#chatgpt-mermaid-\_r_o6\_ .node .label,#chatgpt-mermaid-\_r_o6\_ .image-shape .label,#chatgpt-mermaid-\_r_o6\_ .icon-shape .label{text-align:center;}#chatgpt-mermaid-\_r_o6\_ .node.clickable{cursor:pointer;}#chatgpt-mermaid-\_r_o6\_ .root .anchor path{fill:rgb(175, 175, 175)!important;stroke-width:0;stroke:rgb(175, 175, 175);}#chatgpt-mermaid-\_r_o6\_ .arrowheadPath{fill:rgb(175, 175, 175);}#chatgpt-mermaid-\_r_o6\_ .edgePath .path{stroke:rgb(175, 175, 175);stroke-width:1px;}#chatgpt-mermaid-\_r_o6\_ .flowchart-link{stroke:rgb(175, 175, 175);fill:none;}#chatgpt-mermaid-\_r_o6\_ .edgeLabel{background-color:rgb(14, 14, 14);text-align:center;}#chatgpt-mermaid-\_r_o6\_ .edgeLabel p{background-color:rgb(14, 14, 14);}#chatgpt-mermaid-\_r_o6\_ .edgeLabel rect{opacity:0.5;background-color:rgb(14, 14, 14);fill:rgb(14, 14, 14);}#chatgpt-mermaid-\_r_o6\_ .labelBkg{background-color:rgba(14, 14, 14, 0.5);}#chatgpt-mermaid-\_r_o6\_ .cluster rect{fill:rgb(48, 48, 48);stroke:rgba(255, 255, 255, 0.15);stroke-width:1px;}#chatgpt-mermaid-\_r_o6\_ .cluster text{fill:rgb(237, 237, 237);}#chatgpt-mermaid-\_r_o6\_ .cluster span{color:rgb(237, 237, 237);}#chatgpt-mermaid-\_r_o6\_ div.mermaidTooltip{position:absolute;text-align:center;max-width:200px;padding:2px;font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";font-size:12px;background:rgb(48, 48, 48);border:1px solid rgba(255, 255, 255, 0.15);border-radius:2px;pointer-events:none;z-index:100;}#chatgpt-mermaid-\_r_o6\_ .flowchartTitleText{text-anchor:middle;font-size:18px;fill:rgb(237, 237, 237);}#chatgpt-mermaid-\_r_o6\_ rect.text{fill:none;stroke-width:0;}#chatgpt-mermaid-\_r_o6\_ .icon-shape,#chatgpt-mermaid-\_r_o6\_ .image-shape{background-color:rgb(14, 14, 14);text-align:center;}#chatgpt-mermaid-\_r_o6\_ .icon-shape p,#chatgpt-mermaid-\_r_o6\_ .image-shape p{background-color:rgb(14, 14, 14);padding:2px;}#chatgpt-mermaid-\_r_o6\_ .icon-shape .label rect,#chatgpt-mermaid-\_r_o6\_ .image-shape .label rect{opacity:0.5;background-color:rgb(14, 14, 14);fill:rgb(14, 14, 14);}#chatgpt-mermaid-\_r_o6\_ .label-icon{display:inline-block;height:1em;overflow:visible;vertical-align:-0.125em;}#chatgpt-mermaid-\_r_o6\_ .node .label-icon path{fill:currentColor;stroke:revert;stroke-width:revert;}#chatgpt-mermaid-\_r_o6\_ .node .neo-node{stroke:rgb(31, 78, 148);}#chatgpt-mermaid-\_r_o6\_ [data-look="neo"].node rect,#chatgpt-mermaid-\_r_o6\_ [data-look="neo"].cluster rect,#chatgpt-mermaid-\_r_o6\_ [data-look="neo"].node polygon{stroke:url(#chatgpt-mermaid-\_r_o6\_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-\_r_o6\_ [data-look="neo"].swimlane.cluster rect{filter:none;}#chatgpt-mermaid-\_r_o6\_ [data-look="neo"].node path{stroke:url(#chatgpt-mermaid-\_r_o6\_-gradient);stroke-width:1px;}#chatgpt-mermaid-\_r_o6\_ [data-look="neo"].node .outer-path{filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-\_r_o6\_ [data-look="neo"].node .neo-line path{stroke:rgb(31, 78, 148);filter:none;}#chatgpt-mermaid-\_r_o6\_ [data-look="neo"].node circle{stroke:url(#chatgpt-mermaid-\_r_o6\_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-\_r_o6\_ [data-look="neo"].node circle .state-start{fill:#000000;}#chatgpt-mermaid-\_r_o6\_ [data-look="neo"].icon-shape .icon{fill:url(#chatgpt-mermaid-\_r_o6\_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-\_r_o6\_ [data-look="neo"].icon-shape .icon-neo path{stroke:url(#chatgpt-mermaid-\_r_o6\_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-\_r_o6\_ .node text{font-size:14px;font-weight:600;letter-spacing:normal;fill:rgb(153, 206, 255);}#chatgpt-mermaid-\_r_o6\_ .edgeLabels text{font-size:13px;font-weight:600;letter-spacing:-0.08px;fill:rgb(153, 206, 255);}#chatgpt-mermaid-\_r_o6\_ .node tspan[font-weight="normal"],#chatgpt-mermaid-\_r_o6\_ .edgeLabels tspan[font-weight="normal"]{font-weight:600;}#chatgpt-mermaid-\_r_o6\_ .edgeLabel .label rect{opacity:1;rx:13px;ry:13px;fill:rgb(0, 14, 26);stroke:rgb(26, 62, 95);stroke-width:1px;}#chatgpt-mermaid-\_r_o6\_ .node rect,#chatgpt-mermaid-\_r_o6\_ .node circle,#chatgpt-mermaid-\_r_o6\_ .node ellipse,#chatgpt-mermaid-\_r_o6\_ .node polygon,#chatgpt-mermaid-\_r_o6\_ .node path{fill:rgb(0, 40, 77);stroke:rgba(255, 255, 255, 0.1);stroke-width:1px;}#chatgpt-mermaid-\_r_o6\_ .node rect{rx:16px;ry:16px;}#chatgpt-mermaid-\_r_o6\_ .mermaid-decision .label-container{fill:rgb(0, 14, 26);stroke:rgb(26, 62, 95);stroke-dasharray:2,2;}#chatgpt-mermaid-\_r_o6\_ .edgePaths .flowchart-link{stroke:rgb(175, 175, 175);stroke-width:1px;stroke-linecap:round;stroke-linejoin:round;}#chatgpt-mermaid-\_r_o6\_ .marker{fill:rgb(175, 175, 175);stroke:rgb(175, 175, 175);}#chatgpt-mermaid-\_r_o6\_ :root{--mermaid-font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";}1. Understand the scenario2. Define requirements andguarantees3. Estimate peak capacity4. Design baseline architecture5. Identify scaling bottlenecks6. Select scaling techniques7. Handle failure scenarios8. Evaluate trade-offs and cost

## **Recommended answer structure**

1. **Requirements:** Functional, non-functional and business-critical guarantees.
2. **Capacity estimation:** Peak QPS, concurrent users, read/write ratio, storage and bandwidth.
3. **API design:** Important endpoints and request semantics.
4. **Data modeling:** Entities, relationships, partition keys and storage choices.
5. **High-level architecture:** Services, databases, load balancers, caches and queues.
6. **Scaling deep dive:** The exceptional scenario and its specific bottleneck.
7. **Failure handling:** Retries, failover, consistency, recovery and backpressure.
8. **Trade-offs:** Latency vs consistency, throughput vs cost, availability vs correctness.

## **Example: Big Billion Days**

Instead of simply answering “Design an e-commerce platform,” break the problem into increasingly difficult situations.

| Level                       | Scenario                                                                              |
| --------------------------- | ------------------------------------------------------------------------------------- |
| Level 1 — Normal            | Design an e-commerce platform for 100,000 daily users.                                |
| Level 2 — Growth            | Scale it to 10 million daily users.                                                   |
| Level 3 — Predictable spike | Handle 50x traffic during Big Billion Days.                                           |
| Level 4 — Hotspot           | 1 million users compete for the same product.                                         |
| Level 5 — Component failure | Redis fails during the flash sale.                                                    |
| Level 6 — Cascading failure | Database connections are exhausted, queues accumulate and payment providers time out. |
| Level 7 — Disaster recovery | The primary region becomes unavailable during the sale.                               |
| Level 8 — Cost optimization | Support the same peak traffic at half the infrastructure cost.                        |

This progression is especially useful for your HLD preparation because it trains you to evolve an architecture as constraints change, rather than memorizing standard system design solutions.
