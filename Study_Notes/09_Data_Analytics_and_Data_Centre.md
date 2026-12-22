# B7. Data Analytics + B8. Data Centre

---

# Part 1 — Data Analytics

## 1. Data Analytics Basics

### Types of Data
| Type | Meaning | Examples | Storage |
|---|---|---|---|
| **Structured** | Fixed schema, rows/columns | Bank transactions, Excel, RDBMS tables | SQL databases |
| **Semi-structured** | Tags/markers hain, fixed schema nahi | **JSON, XML**, email (header + body), log files, CSV | NoSQL, data lakes |
| **Unstructured** | Koi predefined format nahi (~80% of all data) | Images, videos, audio, PDFs, social media posts | Data lakes, object storage |

- **Data by nature:** **Qualitative/Categorical** (nominal – gender, colour; ordinal – rating: low/medium/high) vs **Quantitative/Numerical** (discrete – no. of students; continuous – height, temperature)
- **Measurement scales:** **NOIR** — Nominal, Ordinal, Interval (no true zero – °C), Ratio (true zero – weight, income)
- **Primary data** (khud collect – survey) vs **Secondary data** (pehle se available – census)
- **Metadata** = data about data

### Data Analytics Lifecycle
1. **Discovery / Problem definition** — business problem samjho, hypothesis
2. **Data collection / acquisition** — sources se data
3. **Data preparation / cleaning** — missing values, duplicates, outliers, format (yahi ~60–80% time leta hai)
4. **Data exploration (EDA)** — patterns, statistics, visualization
5. **Model building / Analysis** — statistical/ML models
6. **Interpretation & communication** — insights, dashboards, reports
7. **Deployment / Operationalize & monitoring**
- Industry framework: **CRISP-DM** (Business Understanding → Data Understanding → Data Preparation → Modeling → Evaluation → Deployment)

### Applications of Data Analytics in e-Governance
- **Targeted welfare / DBT** — sahi beneficiary identify, duplicate/ghost beneficiaries hataana (Aadhaar seeding)
- **Fraud detection** — GST invoice fraud, tax evasion analytics (Income Tax **Project Insight**)
- **Predictive policing**, crime mapping (CCTNS)
- **Healthcare** — disease surveillance (IDSP, COVID dashboards, **Co-WIN**), resource planning
- **Agriculture** — crop forecasting, soil health, weather advisories, PM-FASAL
- **Smart cities** — traffic management (ICCC – Integrated Command & Control Centres), utilities
- **Education** — dropout prediction, UDISE+, performance dashboards
- **Grievance analytics** — CPGRAMS trends, sentiment analysis
- **Dashboards for monitoring** — **PRAGATI** (PM review), **Gujarat CM Dashboard** (2018 – real-time monitoring of departments & schemes), NITI Aayog dashboards
- **Evidence-based policy making**, citizen feedback analysis

## 2. Data Analysis Fundamentals — 4 Types of Analytics
| Type | Question | Technique | Example | Complexity/Value |
|---|---|---|---|---|
| **Descriptive** | **What happened?** | Reports, dashboards, aggregation, summary statistics | Last month ki sales report | Lowest |
| **Diagnostic** | **Why did it happen?** | Drill-down, root cause, correlation, data mining | Sales kyun giri? | ↑ |
| **Predictive** | **What will happen?** | Regression, ML, forecasting, time-series | Next quarter demand forecast, loan default | ↑ |
| **Prescriptive** | **What should we do?** | Optimization, simulation, recommendation engines | Best delivery route, inventory decision | **Highest** |

### Basic Statistical Measures
- **Central tendency:** **Mean** (average), **Median** (middle value – outliers se kam affected), **Mode** (most frequent)
- **Dispersion (spread):** **Range** (max − min), **Variance** (σ² – mean se squared deviations ka average), **Standard Deviation** (σ = √variance), Interquartile Range (IQR = Q3 − Q1), **Coefficient of Variation** (σ/mean × 100)
- **Shape:** **Skewness** (asymmetry – positive/right skew: mean > median), **Kurtosis** (peakedness)
- **Relationship:** **Correlation** (−1 to +1; Pearson's r) — **correlation ≠ causation**; Covariance
- **Normal distribution:** bell curve, mean = median = mode; **68–95–99.7 rule** (±1σ, ±2σ, ±3σ)
- **Percentiles, quartiles**, **z-score** = (x − μ)/σ
- **Hypothesis testing basics:** null hypothesis, p-value (< 0.05 significant), t-test, chi-square
- **Regression:** linear regression y = a + bx

## 3. Data Warehousing & OLAP

### Data Warehouse
- **Bill Inmon** ("Father of Data Warehousing") definition: **Subject-oriented, Integrated, Time-variant, Non-volatile** collection of data for **decision making**
- **Ralph Kimball** — dimensional modelling, bottom-up (data marts first); Inmon = top-down
- **Data Mart** — ek department ka chhota warehouse (sales mart, finance mart)
- **Architecture:** Data sources → **ETL** → **Staging** → Data Warehouse → Data Marts → OLAP/BI tools/reports
- Tools: Snowflake, Amazon Redshift, Google BigQuery, Azure Synapse, Teradata, Oracle

### OLTP vs OLAP
| | **OLTP** (Online Transaction Processing) | **OLAP** (Online Analytical Processing) |
|---|---|---|
| Purpose | **Day-to-day operations** | **Analysis & decision making** |
| Operations | INSERT, UPDATE, DELETE (short transactions) | Complex **SELECT** queries, aggregations |
| Data | Current, detailed | **Historical**, summarized |
| Design | **Normalized** (3NF) | **Denormalized** (star/snowflake) |
| Users | Clerks, customers (many) | Analysts, managers (few) |
| Size | GB | TB–PB |
| Example | ATM, railway booking, billing | Sales trend analysis, BI dashboard |

### Data Cube & OLAP Operations
- **Data cube** = multidimensional data (e.g., Sales by **Time × Product × Region**)
- **OLAP operations:**
  - **Roll-up (drill-up)** — aggregate up hierarchy (city → state → country) / dimension reduction
  - **Drill-down** — detail me jaana (year → quarter → month)
  - **Slice** — **ek dimension** fix karke sub-cube (Year = 2025)
  - **Dice** — **do ya zyada dimensions** par condition (Year = 2025 AND Region in {Guj, MH})
  - **Pivot (rotate)** — axes badalna (rows ↔ columns)
- OLAP types: **MOLAP** (multidimensional storage – fast), **ROLAP** (relational – scalable), **HOLAP** (hybrid)

### Schema Models
- **Fact table** — measurable/numerical data (sales_amount, quantity) + foreign keys; **Dimension tables** — descriptive context (time, product, customer, location)

| Schema | Structure | Pros | Cons |
|---|---|---|---|
| **Star schema** | **Central fact table + denormalized dimension tables** (star shape) | **Simple, fast queries** (fewer joins) | Redundancy |
| **Snowflake schema** | Star ki dimensions **normalized** into sub-dimensions | Less redundancy, less storage | More joins, slower |
| **Fact Constellation (Galaxy)** | **Multiple fact tables** share dimension tables | Complex business models | Complex |

- **SCD (Slowly Changing Dimensions):** Type 1 (overwrite), Type 2 (new row with history), Type 3 (new column)

## 4. Data Mining — Basics & Techniques
- **Data mining** = large datasets se **hidden patterns, relationships, knowledge** nikalna; **KDD** (Knowledge Discovery in Databases) ka ek step
- **KDD process:** Selection → Preprocessing → Transformation → **Data Mining** → Interpretation/Evaluation

| Technique | Kaam | Algorithms | Example |
|---|---|---|---|
| **Classification** | Predefined classes me assign (**supervised**) | Decision Tree (ID3, C4.5), Naive Bayes, SVM, k-NN, Random Forest | Spam / not spam, loan approve/reject |
| **Clustering** | Similar items ka group (**unsupervised**, no labels) | **K-Means**, Hierarchical, DBSCAN | Customer segmentation |
| **Association rule mining** | Items ke beech relation ("if A then B") | **Apriori**, FP-Growth | **Market basket analysis** (bread → butter) |
| **Regression** | Numeric value predict | Linear, logistic regression | House price |
| **Anomaly / Outlier detection** | Unusual patterns | Isolation forest | Fraud detection |
| **Sequential pattern** | Time order patterns | GSP | Purchase sequence |
| **Text mining** | Unstructured text se insights | NLP | Sentiment analysis |

- **Association metrics:** **Support** (kitni baar itemset aaya), **Confidence** (P(B|A)), **Lift** (>1 positive association)

## 5. Business Intelligence (BI), DSS, MIS

- **Business Intelligence** = technologies, tools & practices jo data ko **actionable insights** me badalte hain (reporting, dashboards, OLAP, data mining)
  - Tools: **Microsoft Power BI**, **Tableau**, Qlik, Looker, SAP BusinessObjects, Apache Superset
  - **KPI dashboards**, scorecards, ad-hoc reporting, self-service BI
- **DSS (Decision Support System)** — interactive system jo managers ko **semi-structured / unstructured decisions** me help kare ("what-if" analysis)
  - Components: **Database**, **Model base**, **User interface** (dialog)
  - Types: data-driven, model-driven, knowledge-driven, communication-driven
  - GDSS (Group DSS), **ESS/EIS** (Executive Support/Information System – top management)
- **MIS (Management Information System)** — **routine, structured reports** for middle management (periodic, summary, exception reports)

**Hierarchy of information systems:**
| Level | System |
|---|---|
| Top (strategic) | **ESS / EIS** |
| Middle (tactical) | **MIS, DSS** |
| Operational | **TPS** (Transaction Processing System) |
| Knowledge workers | KMS, expert systems |

## 6. Big Data & Analytics

### Big Data Characteristics — **5 Vs**
| V | Meaning |
|---|---|
| **Volume** | Huge amount (TB, PB, EB, ZB) |
| **Velocity** | Speed of generation & processing (real-time streams) |
| **Variety** | Different types — structured, semi-, unstructured |
| **Veracity** | Data ki **quality, accuracy, trustworthiness** |
| **Value** | Business value / usefulness nikalna |
- (Original 3 Vs — Doug Laney 2001: Volume, Velocity, Variety; kuch log 7 Vs: + Variability, Visualization)
- Storage units: KB → MB → GB → **TB → PB → EB → ZB → YB** (each 1024×)

### Big Data Technologies
- **Hadoop** (Apache, Doug Cutting – 2006): **HDFS** (distributed storage – NameNode + DataNodes, default block 128 MB, replication 3) + **MapReduce** (processing: Map → Shuffle/Sort → Reduce) + **YARN** (resource management)
- **Apache Spark** — **in-memory** processing, ~100× faster than MapReduce; Spark SQL, MLlib, Streaming
- Hive (SQL on Hadoop), Pig, HBase (NoSQL), **Kafka** (real-time streaming/messaging), Flink, Storm, Sqoop (RDBMS ↔ Hadoop), Flume
- **Batch processing** vs **Stream (real-time) processing**

### Data Lakes
- **Raw data** (all types) ko **native format** me store karne wala central repository; **schema-on-read**
| Data Warehouse | Data Lake |
|---|---|
| Processed, structured | **Raw**, all types |
| **Schema-on-write** | **Schema-on-read** |
| Business analysts | Data scientists |
| Costly storage | Cheap (object storage – S3, ADLS) |
| ETL | **ELT** |
- **Data swamp** — poorly managed data lake
- **Data Lakehouse** — lake + warehouse features (Databricks Delta Lake, Apache Iceberg)

### Applications of Big Data
Healthcare (genomics), banking (fraud), retail (recommendation), telecom (churn), smart cities, agriculture, e-governance (Aadhaar, GSTN, DBT), social media, weather forecasting

## 7. ETL vs ELT, Data Visualization, Data Governance

### ETL vs ELT
| **ETL** (Extract → Transform → Load) | **ELT** (Extract → Load → Transform) |
|---|---|
| Transform **staging server** par, phir warehouse me load | Pehle raw data **load**, phir target (cloud DW/lake) ke andar transform |
| Traditional on-premise data warehouses | **Modern cloud** (Snowflake, BigQuery), data lakes |
| Structured data | All data types, big data |
| Slower for large data | Faster, scalable |
| Tools: Informatica, Talend, SSIS, Pentaho | dbt, Fivetran, cloud-native |

### Data Visualization
- Data ko **charts/graphs/maps** me dikhana taaki patterns jaldi samajh aayein
| Chart | Best for |
|---|---|
| **Bar/Column chart** | Categories compare |
| **Line chart** | **Trend over time** |
| **Pie chart** | **Parts of a whole** (%) — kam categories |
| **Histogram** | **Distribution / frequency** of continuous data |
| **Scatter plot** | **Relationship/correlation** between 2 variables |
| Box plot | Distribution, quartiles, outliers |
| Heat map | Intensity / matrix |
| Geo map / choropleth | Geographic data (GIS) |
| Gantt chart | Project schedule |
| Bubble chart | 3 variables |
- Tools: **Power BI, Tableau**, Excel, Qlik, Google Looker Studio; Python (Matplotlib, Seaborn, Plotly), R (ggplot2), D3.js
- Principles: simplicity, right chart, avoid clutter, proper labels, colour-blind friendly

### Data Governance (Basic)
- Data ki **availability, usability, integrity, security** manage karne ke policies, processes, roles
- Components: **data quality**, **data ownership & stewardship** (Data Owner, **Data Steward**, Data Custodian), **metadata management / data catalog**, data lineage, **master data management (MDM)**, data security & privacy, compliance (**DPDP Act 2023**), data lifecycle
- **Data quality dimensions:** accuracy, completeness, consistency, timeliness, validity, uniqueness
- **CDO** (Chief Data Officer)
- India: **National Data Governance Framework Policy (2022)** — **India Datasets Program**, **IDMO** (India Data Management Office); **NDSAP 2012** (National Data Sharing & Accessibility Policy) → **data.gov.in**

---

# Part 2 — Data Centre

## 1. Data / Network Storage & Management

### Storage Concepts
- **Primary storage** (RAM – volatile), **Secondary** (HDD, SSD), **Tertiary / archival** (tape, optical)
- **HDD** (magnetic, cheaper, slower) vs **SSD** (flash, no moving parts, faster, costly); **NVMe** SSD (PCIe – fastest)
- **Storage types by access:**
  - **Block storage** — data fixed blocks me (SAN, cloud EBS) — databases, VMs
  - **File storage** — hierarchical files/folders (NAS) — shared files
  - **Object storage** — objects + metadata + unique ID, flat namespace, highly scalable (**AWS S3**, Azure Blob) — backups, media, data lakes
- **IOPS** (Input/Output Operations Per Second), throughput, latency
- **Tiered storage:** hot (frequent – SSD), warm, cold (archive – tape/Glacier)

### RAID (Redundant Array of Independent Disks)
| Level | Method | Min disks | Fault tolerance | Note |
|---|---|---|---|---|
| **RAID 0** | **Striping** | 2 | **None** | Fastest, no redundancy |
| **RAID 1** | **Mirroring** | 2 | 1 disk | 50% capacity |
| **RAID 5** | Striping + **distributed parity** | **3** | **1 disk** | Popular balance |
| **RAID 6** | Striping + **double parity** | **4** | **2 disks** | |
| **RAID 10 (1+0)** | Mirroring + striping | **4** | 1 per mirror | Fast + redundant (databases) |

### Storage Technologies — DAS, NAS, SAN
| | **DAS** (Direct Attached Storage) | **NAS** (Network Attached Storage) | **SAN** (Storage Area Network) |
|---|---|---|---|
| Connection | **Directly to one server** (SATA, SAS, USB) | Over **LAN (Ethernet, TCP/IP)** | **Dedicated high-speed network** (**Fibre Channel**, iSCSI) |
| Access level | Block | **File-level** | **Block-level** |
| Protocols | SATA/SAS/SCSI | **NFS** (Linux), **SMB/CIFS** (Windows) | **FC, iSCSI**, FCoE, NVMe-oF |
| Sharing | No (single server) | Yes (multiple clients) | Yes (multiple servers) |
| Cost | Cheapest | Medium | **Most expensive** |
| Use | Small setups, PC | File sharing, home/SMB | **Enterprise, databases, virtualization** |

### Types of Network Storage
- **NAS**, **SAN**, **Unified storage** (NAS + SAN), **Cloud storage** (S3, Google Drive), **Object storage**, **Software-Defined Storage (SDS)** (Ceph, VMware vSAN), **Hyper-converged infrastructure (HCI)** (compute + storage + network ek box me – Nutanix), Storage virtualization

### Data Backup & Recovery
- Backup types: **Full, Incremental, Differential** (see Databases file), Mirror, Snapshot, Continuous Data Protection (CDP)
- **3-2-1 rule:** **3 copies**, **2 different media**, **1 offsite** (modern: 3-2-1-1-0 → +1 offline/immutable, 0 errors)
- Backup media: tape (LTO), disk, cloud
- **Air-gapped / immutable backups** — **ransomware** se bachav
- Backup testing (restore drills) zaroori

### Data Lifecycle Management (DLM)
**Create/Capture → Store → Use/Process → Share → Archive → Destroy/Purge**
- Retention policies, legal hold, secure deletion (data sanitization – **NIST 800-88**, degaussing, shredding)
- **ILM (Information Lifecycle Management)** — data ki value ke hisaab se storage tier

## 2. High Availability & Disaster Recovery

- **High Availability (HA)** — system **maximum uptime** ke saath chale; redundancy (servers, power, network), **clustering**, **load balancing**, **failover** (active-active / active-passive)
- **Availability "nines":**
  | Availability | Downtime per year |
  |---|---|
  | 99% (two nines) | ~3.65 days |
  | 99.9% (three nines) | ~8.76 hours |
  | 99.99% (four nines) | ~52.6 minutes |
  | 99.999% (five nines) | **~5.26 minutes** |
- **Fault Tolerance** — component fail hone par bhi **zero interruption** (HA se zyada strict; full redundancy, e.g., RAID, dual power supply)
- **SPOF (Single Point of Failure)** — avoid karna
- **Business Continuity Planning (BCP)** — disaster ke dauraan **business functions chalte rahein** — broader (people, process, technology, facilities); **BIA (Business Impact Analysis)** first step; standard **ISO 22301**
- **Disaster Recovery (DR)** — BCP ka IT part: disaster ke baad **IT systems & data restore** karna; **DR site**, DR drills
- **RPO (Recovery Point Objective)** — **kitna data loss acceptable hai** (time me) → backup frequency decide karta hai. RPO = 1 hour → har ghante backup
- **RTO (Recovery Time Objective)** — **kitne time me system wapas chalu hona chahiye** (max acceptable downtime)
- 🔑 Yaad rakho: **RPO = Data (Point in past)**, **RTO = Time (to restore)**
- **DR site types:**
  | Site | Readiness | Cost | RTO |
  |---|---|---|---|
  | **Hot site** | Fully equipped, real-time replicated data | Highest | Minutes–hours |
  | **Warm site** | Hardware + partial data | Medium | Hours–days |
  | **Cold site** | Sirf space, power, cooling | Lowest | Days–weeks |
  | Cloud DR / **DRaaS** | Cloud-based | Pay-as-you-go | Varies |
- **Data Centre Tiers (Uptime Institute):**
  | Tier | Availability | Downtime/yr | Redundancy |
  |---|---|---|---|
  | Tier I | 99.671% | 28.8 hrs | Basic, no redundancy |
  | Tier II | 99.741% | 22 hrs | Redundant components (N+1) |
  | **Tier III** | **99.982%** | **1.6 hrs** | **Concurrently maintainable** (N+1) |
  | **Tier IV** | **99.995%** | **26.3 min** | **Fault tolerant** (2N / 2N+1) |
- Data centre infrastructure: **UPS**, DG sets (generator), **PDU**, **precision cooling (CRAC/CRAH)**, hot aisle/cold aisle containment, raised floor, fire suppression (FM-200, Novec, inert gas — water nahi), access control, CCTV, **BMS/DCIM**
- **PUE (Power Usage Effectiveness)** = Total facility power / IT equipment power — **ideal = 1.0** (lower better)

## 3. Virtualization
- **Virtualization** — ek physical machine par **multiple virtual machines (VMs)**, har VM ka apna OS; hardware abstraction
- **Hypervisor (VMM – Virtual Machine Monitor)** — VMs create & run karta hai
  | **Type 1 – Bare-metal** | **Type 2 – Hosted** |
  |---|---|
  | **Directly hardware par** chalta hai | Host OS ke upar chalta hai |
  | Faster, secure, enterprise/data centre | Desktop/testing |
  | **VMware ESXi, Microsoft Hyper-V, Citrix XenServer, KVM**, Xen | **Oracle VirtualBox, VMware Workstation**, Parallels |
- **Types of virtualization:**
  - **Server virtualization** — ek server par multiple VMs (consolidation)
  - **Storage virtualization** — multiple physical storage → ek logical pool (SAN virtualization, vSAN)
  - **Network virtualization** — virtual networks, VLAN, VXLAN, SDN, NFV
  - **Desktop virtualization (VDI)** — desktop server par, user remotely access (Citrix, VMware Horizon)
  - **Application virtualization**, Data virtualization
- **Full virtualization** (unmodified guest OS) vs **Para-virtualization** (modified guest OS, Xen) vs **Hardware-assisted** (Intel VT-x, AMD-V)
- **Benefits:** server consolidation, cost saving, better resource utilization, isolation, quick provisioning, **snapshots**, **live migration** (VMware **vMotion**), DR easier, green IT
- *(Gujarati syllabus additional)* **Virtualization vs Containerization:** VM me full guest OS (heavy, strong isolation); container host OS kernel share karta hai (light, fast) — Docker. **Kubernetes** = container orchestration (scheduling, scaling, self-healing; pods, nodes, cluster, control plane). **Monitoring tools:** **Prometheus** (metrics collection, time-series DB, alerting) + **Grafana** (dashboards/visualization)

## 4. Cloud Computing

### Fundamentals
- **NIST definition (SP 800-145):** on-demand network access to shared pool of configurable computing resources
- **5 Essential characteristics (NIST):**
  1. **On-demand self-service**
  2. **Broad network access**
  3. **Resource pooling** (multi-tenancy)
  4. **Rapid elasticity** (scale up/down)
  5. **Measured service** (pay-per-use)

### Service Models
| Model | Provider manages | You manage | Examples |
|---|---|---|---|
| **IaaS** (Infrastructure) | Hardware, network, storage, virtualization | **OS, middleware, runtime, apps, data** | **AWS EC2**, Azure VMs, Google Compute Engine |
| **PaaS** (Platform) | + OS, runtime, middleware | **Apps & data** | **Google App Engine**, Azure App Service, Heroku, AWS Elastic Beanstalk |
| **SaaS** (Software) | **Everything** | Sirf use (data/config) | **Gmail, Microsoft 365, Salesforce**, Zoom, Google Docs |
- Pizza analogy: IaaS = ghar par khud banao (oven diya), PaaS = take & bake, SaaS = restaurant me khao
- Others: **FaaS** (serverless – Lambda), DaaS, **STaaS**, BaaS, **SECaaS**, DBaaS, **DRaaS**
- **Shared Responsibility Model** — security provider aur customer dono ki (provider = "security **of** the cloud", customer = "security **in** the cloud")

### Deployment Models
| Model | Description | Example |
|---|---|---|
| **Public cloud** | Third-party provider, shared (multi-tenant), internet | AWS, Azure, GCP |
| **Private cloud** | Ek organisation ke liye dedicated (on-prem ya hosted) | Govt department ka private cloud, OpenStack |
| **Hybrid cloud** | Public + private, data/apps move ho sakte hain | Sensitive data private, web app public |
| **Community cloud** | Common concerns wale organisations share karein | **Government Community Cloud (GCC)**, MeghRaj |
| **Multi-cloud** | **Multiple public cloud providers** ek saath (vendor lock-in avoid) | AWS + Azure |

### Benefits & Challenges
| Benefits | Challenges |
|---|---|
| **CapEx → OpEx** (no upfront hardware) | **Security & privacy** concerns |
| Scalability & elasticity | **Vendor lock-in** |
| Pay-as-you-go | **Data sovereignty** / compliance |
| High availability, DR | Internet dependency, latency |
| Global reach, fast deployment | Downtime / outages |
| Automatic updates | Cost management (cloud sprawl) |
| | Limited control, skill gap |

### Government Community Cloud — **MeghRaj (GI Cloud)**
- **GI Cloud = Government of India Cloud**, initiative of **MeitY**, launched **2014** (policy framework Feb 2014 approx.)
- Aim: govt ke ICT spending optimize, fast deployment of e-gov apps, re-use
- Components: **National Cloud** by **NIC** (data centres: Delhi, Pune, Hyderabad, Bhubaneswar), **eGov AppStore** (reusable apps), empanelled private CSPs
- **MeitY cloud empanelment** — CSPs (Cloud Service Providers) ko **STQC audit** ke baad empanel kiya jaata hai; govt depts sirf empanelled CSPs use karte hain
- **Data localization:** govt data **India me hi** store hona chahiye
- **Government Community Cloud (GCC):** MeitY guidelines ke under CSPs govt ke liye **dedicated, segregated community cloud** offer karte hain — services: IaaS, PaaS, SaaS, DR, backup, security; e.g., Gujarat govt bhi GSDC + cloud use karta hai
- **GI Cloud services:** Virtual servers, storage, backup, DR, **SaaS apps**, eGov AppStore, Cloud Management Portal

### Data Sovereignty
- Data **us desh ke kanoon** ke under aata hai jahan woh **physically store** hai
- Related: **Data localization** (data desh ke andar rakhna zaroori), **data residency**
- India: **RBI (2018)** — payment data India me store; **MeitY** — govt data India me; **DPDP Act 2023** — cross-border transfer allowed except **blacklisted countries** (negative list approach)
- **Sovereign cloud** concept

### Cloud Platforms & Technologies (Awareness)
| Platform | By | Launch | Key services |
|---|---|---|---|
| **AWS** (Amazon Web Services) | Amazon | **2006** | EC2 (compute), **S3** (object storage), RDS, Lambda, VPC, IAM, CloudFront (CDN), Glacier |
| **Microsoft Azure** | Microsoft | 2010 | Azure VMs, Blob Storage, Azure SQL, Azure Functions, Azure AD (Entra ID) |
| **GCP** (Google Cloud Platform) | Google | 2008 (App Engine) | Compute Engine, Cloud Storage, **BigQuery**, GKE (Kubernetes), Cloud Functions |
| **OpenStack** | **Open source** (NASA + Rackspace, **2010**) | | **Private cloud IaaS**: **Nova** (compute), **Swift** (object storage), **Cinder** (block storage), **Neutron** (networking), **Keystone** (identity), **Glance** (images), **Horizon** (dashboard) |
| **VMware** | VMware (now Broadcom) | | **vSphere** (ESXi + **vCenter**), vSAN, NSX (network virtualization), vMotion, VMware Cloud Foundation |
- Market share leader: **AWS** > Azure > GCP
- Indian CSPs: NIC, Yotta, CtrlS, Sify, Jio Cloud, ESDS, RailTel

## 5. Emerging Trends in Data Centres
- **Edge Computing** — data ko **source ke paas** process karna (cloud ki jagah) → **low latency**, kam bandwidth; IoT, autonomous vehicles, 5G; **Fog computing** (edge aur cloud ke beech layer – Cisco)
- **Green Data Centres** — energy-efficient: **low PUE**, renewable energy (solar/wind), free cooling, **liquid/immersion cooling**, virtualization, efficient UPS, heat reuse, LEED certification
- **AI in Data Centre Operations (Overview)** — **AIOps**: predictive maintenance, anomaly detection, automated cooling optimization (Google DeepMind ne cooling energy ~40% kam ki), capacity planning, security threat detection; also **AI data centres** — GPU clusters for AI training (high power density)
- **Software-Defined Data Centre (SDDC) — Introduction** — **saari infrastructure (compute, storage, network) virtualized** aur **software se automatically manage**; components: **SDC** (software-defined compute – server virtualization), **SDS** (storage), **SDN** (networking), + management & automation layer; e.g., VMware Cloud Foundation
- Others: **Hyper-converged infrastructure (HCI)**, modular/containerized data centres, **micro data centres**, hyperscale data centres, **DCIM**, colocation

---

## 🎯 Practice MCQs

1. JSON/XML kaunsa data type? → **Semi-structured**
2. "Why did it happen?" → **Diagnostic analytics**
3. OLAP me ek dimension fix karna → **Slice**; multiple → **Dice**
4. Central fact table + denormalized dimensions → **Star schema**
5. Market basket analysis algorithm → **Apriori**
6. 5 Vs me data accuracy → **Veracity**
7. Schema-on-read → **Data Lake**
8. Bill Inmon ne warehouse ki characteristics — **Subject-oriented, Integrated, Time-variant, Non-volatile**
9. Block-level access over Fibre Channel → **SAN**; file-level over LAN → **NAS**
10. RAID 5 minimum disks → **3**
11. Acceptable data loss (time) → **RPO**; acceptable downtime → **RTO**
12. Type 1 hypervisor example → **VMware ESXi / Hyper-V / KVM**
13. Gmail kaunsa service model → **SaaS**; EC2? → **IaaS**
14. MeghRaj kis ministry ka? → **MeitY**
15. OpenStack me compute component → **Nova**; object storage → **Swift**
16. Ideal PUE → **1.0**
17. Tier IV data centre → **Fault tolerant, 99.995%**

---

**⏭️ Next:** [10_Cyber_Security.md](10_Cyber_Security.md)
