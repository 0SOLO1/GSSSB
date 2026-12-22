# B2. Software Engineering + B3. Application Development

---

# Part 1 — Software Engineering

## 1. Fundamentals
- **Software Engineering:** systematic, disciplined, measurable approach to develop, operate & maintain software (IEEE definition)
- **Software crisis (1960s)** → over budget, late, low quality → SE discipline aaya (term 1968 NATO conference)
- **Characteristics of good software:** correctness, reliability, efficiency, usability, maintainability, portability, scalability, security
- Software **wear out nahi hota**, deteriorate hota hai (changes se)

## 2. SDLC (Software Development Life Cycle)
**Phases:**
1. **Requirement gathering & analysis** (feasibility study → SRS)
2. **System design** (HLD – High Level Design, LLD – Low Level Design)
3. **Implementation / Coding**
4. **Testing**
5. **Deployment**
6. **Maintenance**

**Feasibility study types:** Technical, Economic (cost-benefit), Operational, Legal, Schedule (**TELOS**)

## 3. Process Models

| Model | Key idea | Kab use karein | Drawback |
|---|---|---|---|
| **Waterfall** (Royce, 1970) | Linear, ek phase khatam phir next | Requirements clear & fixed | Changes mushkil, late testing |
| **V-Model** | Har dev phase ke saamne testing phase (Verification & Validation) | Safety-critical | Rigid |
| **Prototype** | Pehle working sample, user feedback | Requirements unclear | Cost badh sakti hai |
| **Incremental** | Parts me deliver | Early delivery chahiye | Planning zaroori |
| **Iterative** | Repeat cycles me improve | Large projects | |
| **Spiral** (Boehm, 1986) | **Risk analysis** har loop me; 4 quadrants | **High-risk, large** projects | Expensive, complex |
| **RAD** | Rapid Application Development, component reuse, 60–90 days | Short timeline | Skilled team chahiye |
| **Agile** | Short iterations (sprints), customer collaboration | Changing requirements | Documentation kam |

- **V-Model mapping:** Requirements ↔ Acceptance testing, System design ↔ System testing, Architecture ↔ Integration testing, Module design ↔ Unit testing

## 4. Software Requirements
- **Functional requirements:** system *kya* karega (login, generate report)
- **Non-functional requirements:** *kaise* karega — performance, security, usability, reliability, scalability
- **Domain requirements**
- **Elicitation techniques:** Interviews, Questionnaires, Brainstorming, **JAD** (Joint Application Development), Observation, Prototyping, Use cases, Document analysis
- **SRS (Software Requirements Specification):** IEEE **830** standard (ab ISO/IEC/IEEE 29148)
  - Good SRS: correct, unambiguous, complete, consistent, verifiable, modifiable, traceable
  - SRS *what* batata hai, *how* nahi
- **Requirement Traceability Matrix (RTM)** – requirements ↔ test cases

## 5. Software Architecture & Design
- **Architecture styles:** Layered (n-tier), Client-Server, **MVC**, Microservices, Event-driven, Monolithic, Service-Oriented (SOA), Pipe & Filter
- **Design concepts:** Abstraction, Modularity, Information hiding, Refinement
- **Coupling** (modules ke beech dependency) → **LOW** honi chahiye
  - Best → worst: Data < Stamp < Control < External < Common < **Content (worst)**
- **Cohesion** (module ke andar elements ka relation) → **HIGH** honi chahiye
  - Best → worst: **Functional (best)** > Sequential > Communicational > Procedural > Temporal > Logical > Coincidental (worst)
- **Golden rule: High Cohesion, Low Coupling**
- Design tools: **DFD** (Data Flow Diagram – Level 0 = **Context diagram**), ER diagram, Flowchart, Structure chart, Data Dictionary, Decision table

## 6. Project Management
- **Triple constraint:** Scope, Time, Cost (→ Quality)
- **Estimation:**
  - **LOC** (Lines of Code), **Function Point (FP)** analysis
  - **COCOMO** (Boehm): Organic, Semi-detached, Embedded modes; Effort = a(KLOC)ᵇ
- **Scheduling:**
  - **Gantt chart** — bar chart of tasks vs time
  - **PERT** — Program Evaluation & Review Technique; expected time = **(O + 4M + P)/6**
  - **CPM (Critical Path Method)** — longest path = minimum project duration; critical path par **slack/float = 0**
- **WBS** (Work Breakdown Structure)
- **Risk management:** identify → analyze → plan → monitor
- **Brooks' law:** late project me log add karne se aur late hota hai

## 7. Software Quality Assurance (SQA)
- **QA** (process-oriented, prevent defects) vs **QC** (product-oriented, find defects)
- **Standards:** ISO 9001, **CMMI** (Capability Maturity Model Integration – 5 levels: **Initial, Managed, Defined, Quantitatively Managed, Optimizing**), Six Sigma (3.4 defects per million)
- **Reviews:** walkthrough, inspection (formal), peer review
- **Metrics:** defect density, cyclomatic complexity, MTTF/MTBF

## 8. Software Testing
- **Verification** = "Are we building the product **right**?" (reviews, static)
- **Validation** = "Are we building the **right** product?" (testing, dynamic)

**Levels:**
1. **Unit testing** — single module (developer)
2. **Integration testing** — modules milake (Top-down → **stubs**, Bottom-up → **drivers**, Big-bang)
3. **System testing** — poora system
4. **Acceptance testing** — customer (**Alpha** – developer site par; **Beta** – real users, customer site)

**Techniques:**
| Black-box | White-box | Grey-box |
|---|---|---|
| Code nahi dekhte, input-output | Internal code/logic | Partial knowledge |
| Equivalence partitioning, **Boundary Value Analysis**, Decision table, State transition | Statement, branch, path coverage, **cyclomatic complexity** | |

- **Cyclomatic complexity V(G) = E − N + 2P** (E = edges, N = nodes, P = connected components) = decision points + 1
- **Other testing:** Regression (change ke baad purana kaam check), Smoke (basic build check), Sanity, Performance, **Load**, **Stress** (limit se zyada), Security, Usability, A/B
- **Bug life cycle:** New → Assigned → Open → Fixed → Retest → Verified → Closed (or Reopened)
- **Error** (human mistake) → **Defect/Bug** (code me) → **Failure** (run time par galat result)

## 9. Configuration & Version Management
- **SCM (Software Configuration Management):** changes ko identify, control, track karna
- **Baseline:** formally reviewed & approved version
- **Version Control Systems:**
  - **Centralized:** SVN, CVS
  - **Distributed:** **Git**, Mercurial
- Semantic versioning: **MAJOR.MINOR.PATCH** (e.g., 2.4.1)

## 10. Maintenance
| Type | Purpose | Share |
|---|---|---|
| **Corrective** | Bugs fix | ~20% |
| **Adaptive** | New environment (OS, hardware) ke liye change | ~25% |
| **Perfective** | New features / performance improve | **~50% (largest)** |
| **Preventive** | Future problems rokna, refactoring | ~5% |

- Maintenance = total software cost ka **60–70%**
- **Reverse engineering, Re-engineering, Refactoring** (behaviour same, code structure better)

## 11. DevOps & CI/CD
- **DevOps** = Development + Operations ka collaboration; culture + automation
- **CI (Continuous Integration):** developers code baar-baar merge karein, har merge par automated build & test
- **CD:** **Continuous Delivery** (deploy ready, manual approval) vs **Continuous Deployment** (automatically production)
- **DevOps lifecycle:** Plan → Code → Build → Test → Release → Deploy → Operate → Monitor
- **Tools:** Jenkins, GitHub Actions, GitLab CI (CI/CD); Docker, Kubernetes (containers); Ansible, Puppet, Chef (config management); Terraform (Infrastructure as Code); Prometheus, Grafana, Nagios (monitoring); Selenium (test automation); Maven, Gradle (build)
- **DevSecOps:** security har stage me ("shift left")
- **IaC (Infrastructure as Code)**

## 12. UML Diagrams
- **UML** = Unified Modeling Language (OMG standard); creators: **Booch, Rumbaugh, Jacobson** ("Three Amigos")
- **UML 2.x — 14 diagrams:** 7 Structural + 7 Behavioral

| Structural (static) | Behavioral (dynamic) |
|---|---|
| **Class**, Object, Component, Deployment, Package, Composite structure, Profile | **Use Case**, **Sequence**, Activity, State machine, Communication, Timing, Interaction overview |

- **Use Case diagram:** **Actors** (stick figure), use cases (oval), system boundary; relationships: **<<include>>** (hamesha), **<<extend>>** (optional), generalization
- **Class diagram:** class box (name | attributes | methods); visibility: **+ public, − private, # protected, ~ package**
  - Relationships: **Association** (line), **Aggregation** (hollow diamond ◇ – weak "has-a"), **Composition** (filled diamond ◆ – strong, part dies with whole), **Inheritance/Generalization** (hollow triangle ▷), Dependency (dashed arrow)
- **Sequence diagram:** objects ke beech messages **time order** me; **lifeline** (dashed vertical), activation bar, synchronous/asynchronous messages

## 13. Agile & Scrum
**Agile Manifesto (2001) — 4 values:**
1. **Individuals and interactions** over processes and tools
2. **Working software** over comprehensive documentation
3. **Customer collaboration** over contract negotiation
4. **Responding to change** over following a plan
+ **12 principles**

**Scrum:**
- **Roles (3):** **Product Owner** (backlog prioritize, business value), **Scrum Master** (facilitator, impediments hatata hai), **Development Team** (self-organizing, 3–9 log)
- **Events:** **Sprint** (1–4 weeks, usually 2), **Sprint Planning**, **Daily Scrum/Stand-up** (15 min), **Sprint Review** (demo), **Sprint Retrospective** (process improvement)
- **Artifacts:** **Product Backlog**, **Sprint Backlog**, **Increment**
- **User story:** "As a <user>, I want <goal>, so that <benefit>"
- **Story points**, **Velocity**, **Burndown chart** (remaining work vs time), Definition of Done
- Other Agile: **Kanban** (WIP limits, board: To Do | In Progress | Done), **XP** (Extreme Programming – pair programming, TDD), Lean, FDD

## 14. Git & GitHub Workflow
- **Git** — distributed VCS, created by **Linus Torvalds (2005)**
- **3 areas:** Working directory → **Staging area (index)** → **Repository (commits)**

| Command | Kaam |
|---|---|
| `git init` | Naya repo |
| `git clone <url>` | Remote repo copy |
| `git status` | Current status |
| `git add <file>` | Staging me daalo |
| `git commit -m "msg"` | Snapshot save |
| `git log` | History |
| `git branch` / `git checkout -b` / `git switch` | Branch banana/badalna |
| `git merge` | Branch jodna |
| `git rebase` | Commits ko naye base par lagana (linear history) |
| `git pull` | **fetch + merge** |
| `git fetch` | Remote changes download (merge nahi) |
| `git push` | Remote par bhejna |
| `git stash` | Temporary changes save |
| `git revert` | Naya commit jo purane ko undo kare (safe) |
| `git reset` | HEAD ko peeche le jaana (history badalta hai) |
| `git diff` | Changes dekhna |

- **GitHub workflow:** Fork → Clone → Branch → Commit → Push → **Pull Request (PR)** → Code review → Merge
- **Merge conflict:** do branches me same line badli → manually resolve
- `.gitignore` — files jo track nahi karni
- **Branching strategies:** GitFlow (main, develop, feature, release, hotfix), GitHub Flow (main + feature branches), Trunk-based
- GitHub features: Issues, Actions (CI/CD), Pages, Projects; alternatives: GitLab, Bitbucket

## 15. Secure SDLC (SSDLC)
- Security ko **har phase** me shamil karna, end me nahi ("**Shift-left security**")

| SDLC phase | Security activity |
|---|---|
| Requirements | Security requirements, compliance (DPDP, IT Act) |
| Design | **Threat modeling** (**STRIDE**: Spoofing, Tampering, Repudiation, Information disclosure, Denial of service, Elevation of privilege), secure architecture review |
| Coding | **Secure coding standards** (OWASP), code review, **SAST** (Static Application Security Testing) |
| Testing | **DAST** (Dynamic), penetration testing, **VAPT**, fuzzing |
| Deployment | Secure configuration, hardening, secrets management |
| Maintenance | Patching, monitoring, incident response |

- Frameworks: **Microsoft SDL**, OWASP SAMM, NIST SSDF
- **SCA** (Software Composition Analysis) — third-party library vulnerabilities; **SBOM** (Software Bill of Materials)

---

# Part 2 — Application Development

## 1. Web Technologies — Fundamentals
- **WWW** — **Tim Berners-Lee (1989, CERN)**
- **Client-Server model:** browser (client) → request → web server → response
- **HTTP** (port **80**), **HTTPS** (port **443**, TLS encryption)
- **HTTP methods:** **GET** (read), **POST** (create), **PUT** (replace/update), **PATCH** (partial update), **DELETE**; HEAD, OPTIONS
  - GET, PUT, DELETE = **idempotent**; POST = not idempotent
- **HTTP status codes:**
  | Code | Meaning |
  |---|---|
  | 1xx | Informational |
  | **2xx** | Success — **200 OK**, 201 Created, 204 No Content |
  | **3xx** | Redirect — 301 Moved Permanently, 302 Found, 304 Not Modified |
  | **4xx** | Client error — 400 Bad Request, **401 Unauthorized**, **403 Forbidden**, **404 Not Found**, 429 Too Many Requests |
  | **5xx** | Server error — **500 Internal Server Error**, 502 Bad Gateway, 503 Service Unavailable |
- **URL** structure: `https://www.example.gov.in:443/path?id=10#section` → protocol, domain, port, path, query, fragment
- **Cookies** (client side), **Session** (server side), Local Storage, Session Storage
- **HTTP is stateless**

## 2. Front-end Development
- **HTML** (structure) — HTML5 tags: `<header>`, `<nav>`, `<section>`, `<article>`, `<footer>`, `<video>`, `<audio>`, `<canvas>`; semantic HTML
- **CSS** (style) — selectors, **box model (content → padding → border → margin)**, Flexbox, Grid, media queries (**responsive design**)
  - Specificity: inline > ID > class > element
- **JavaScript** (behaviour) — DOM manipulation, events, **AJAX / Fetch API** (async requests), JSON, Promises, async/await
- **Frameworks/libraries:** **React** (Meta – component, Virtual DOM), **Angular** (Google – TypeScript, full framework), **Vue.js**, Bootstrap, Tailwind CSS
- **SPA (Single Page Application)** vs MPA

## 3. Back-end Development
- Server-side logic, database, authentication, APIs
- **Languages/Frameworks:** Java (**Spring Boot**), Python (**Django**, Flask, FastAPI), JavaScript (**Node.js** + Express), PHP (Laravel), C# (**ASP.NET**), Go, Ruby on Rails
- **Web servers:** Apache HTTP Server, **Nginx**, Microsoft **IIS**, Apache Tomcat (Java servlet container)
- **Stacks:** **LAMP** (Linux, Apache, MySQL, PHP), **MEAN** (MongoDB, Express, Angular, Node), **MERN** (React ke saath)
- ORM (Object Relational Mapping): Hibernate, Django ORM, Sequelize

## 4. API Development & Integration
- **API** = Application Programming Interface — do software ke beech contract
- **REST (Representational State Transfer)** — Roy Fielding (2000)
  - Principles: **Client-server, Stateless, Cacheable, Uniform interface, Layered system**, Code on demand (optional)
  - Resources URL se: `GET /api/users/10`
  - Data format: mostly **JSON**
- **SOAP** — XML-based protocol, WSDL, strict, enterprise/banking
- **API documentation:** **OpenAPI / Swagger**, Postman (testing)
- **API Gateway:** single entry point — routing, auth, rate limiting, logging (Kong, AWS API Gateway, Apigee)
- **Webhooks:** event hone par server khud callback kare
- **Integration:** third-party APIs (payment gateway, Aadhaar eKYC, DigiLocker, SMS gateway)
- India: **API Setu** (government API platform)

## 5. UI/UX Design
- **UI (User Interface):** look — layout, colors, typography, buttons
- **UX (User Experience):** feel — ease of use, satisfaction, user journey
- **UX process:** Research → Personas → Wireframe → **Prototype** → Usability testing → Iterate
- **Design thinking:** Empathize → Define → Ideate → Prototype → Test
- **Principles:** consistency, simplicity, feedback, visibility, error prevention, accessibility
- **Nielsen's 10 usability heuristics** (visibility of system status, match with real world, user control, consistency, error prevention...)
- **Accessibility:** **WCAG** (Web Content Accessibility Guidelines – W3C); India: **GIGW** (Guidelines for Indian Government Websites) — NIC/MeitY
- **Tools:** Figma, Adobe XD, Sketch, Balsamiq (wireframe)
- Mobile-first design, responsive design

## 6. Cloud & Modern Application Development

### Cloud-based Hosting (Basics)
- App ko on-premise server ki jagah cloud (AWS, Azure, GCP, MeghRaj) par host karna
- Options: VM (IaaS – EC2), PaaS (Heroku, Azure App Service, Google App Engine), containers, serverless
- Benefits: scalability (**auto-scaling**), pay-as-you-go, high availability, **load balancer**, CDN

### Microservices
- App ko chhoti, independent services me todna — har service apna kaam + apna DB, independent deploy, APIs se communicate
| Monolithic | Microservices |
|---|---|
| Ek single codebase/deploy | Many small services |
| Simple to start | Complex (network, monitoring) |
| Scale = poora app | Scale individual service |
| Ek failure poora app gira sakta hai | Fault isolation |
- Supporting: API gateway, service discovery, message queues (Kafka, RabbitMQ), containers

### Docker & Containerization
- **Container:** app + dependencies ek lightweight package me — "works on my machine" problem solve
- **Docker (2013)** — popular container platform
  - **Dockerfile** → build → **Image** (read-only template) → run → **Container** (running instance)
  - **Docker Hub** — image registry
  - **Docker Compose** — multi-container apps (YAML)
- **Container vs VM:**
  | VM | Container |
  |---|---|
  | Apna full guest OS | **Host OS kernel share** |
  | Heavy (GBs), slow boot (minutes) | Light (MBs), fast (seconds) |
  | Hypervisor | Container engine (Docker) |
  | Strong isolation | Process-level isolation |
- **Kubernetes (K8s)** — container **orchestration** (Google ne banaya, ab CNCF): pods, nodes, cluster, auto-scaling, self-healing, rolling updates

### Serverless Computing
- Developer sirf **function/code** likhta hai, server management cloud provider karta hai
- **FaaS (Function as a Service):** **AWS Lambda**, Azure Functions, Google Cloud Functions
- **Event-driven**, auto-scale, **pay per execution**
- Drawbacks: **cold start** latency, vendor lock-in, execution time limit
- "Serverless" ka matlab server nahi hai aisa **nahi** — bas aapko manage nahi karna

## 7. Mobile Platforms — Flutter / React Native
- **Native:** Android (Java/**Kotlin**, Android Studio), iOS (**Swift**/Objective-C, Xcode)
- **Cross-platform (ek code → Android + iOS):**
  | | **Flutter** | **React Native** |
  |---|---|---|
  | By | **Google (2017)** | **Meta/Facebook (2015)** |
  | Language | **Dart** | **JavaScript** / TypeScript |
  | UI | Own widgets (Skia/Impeller rendering engine) | Native components |
  | Feature | **Hot reload** | Fast refresh |
- **Hybrid apps:** Ionic, Cordova (WebView)
- App stores: Google Play, Apple App Store; India govt: **UMANG** app, Mobile Seva AppStore

## 8. REST vs GraphQL (Overview)
| | **REST** | **GraphQL** |
|---|---|---|
| By | Roy Fielding (2000) | **Facebook (2012, open-source 2015)** |
| Endpoints | **Multiple** (/users, /posts) | **Single** (/graphql) |
| Data fetch | Fixed response → **over-fetching / under-fetching** | Client exactly wahi maange jo chahiye |
| Operations | HTTP methods | **Query** (read), **Mutation** (write), **Subscription** (real-time) |
| Schema | Optional (OpenAPI) | **Strongly typed schema** zaroori |
| Caching | HTTP caching easy | Complex |

## 9. Authentication — JWT / OAuth (Basics)
- **Authentication** = aap kaun ho (identity verify); **Authorization** = aap kya kar sakte ho (permissions)

### JWT (JSON Web Token)
- Format: **`Header.Payload.Signature`** (3 parts, Base64URL encoded, dots se separated)
  - Header: algorithm (HS256, RS256), type
  - Payload: **claims** (user id, role, `exp` expiry, `iat`)
  - Signature: tamper-proof banata hai
- **Stateless** — server session store nahi karta
- ⚠️ Payload **encrypted nahi** sirf encoded hota hai → sensitive data mat rakho
- Token `Authorization: Bearer <token>` header me jaata hai

### OAuth 2.0
- **Authorization framework** — third-party app ko password diye bina limited access ("Login with Google")
- **Roles:** Resource Owner (user), Client (app), Authorization Server, Resource Server
- **Access token** (short-lived), **Refresh token** (naya access token lene ke liye)
- **Grant types:** Authorization Code (+ **PKCE**), Client Credentials, Device code (Implicit/Password – deprecated)
- **OpenID Connect (OIDC)** = OAuth 2.0 + **authentication** layer (ID token – JWT)
- **SSO (Single Sign-On):** ek login se multiple apps — SAML, OIDC; India: **Jan Parichay** (NIC SSO for govt apps)

## 10. Progressive Web Apps (PWA)
- Website jo **app jaisa** behave kare — install ho sake, offline chale, push notifications
- **Key components:**
  - **Service Worker** — background script, **offline caching**, push notifications
  - **Web App Manifest** (manifest.json) — name, icons, theme, "Add to Home Screen"
  - **HTTPS** zaroori
- Features: responsive, fast, reliable (offline), engaging; app store ki zaroorat nahi
- Examples: Twitter Lite, Starbucks, Flipkart Lite
- Tool: **Google Lighthouse** (PWA audit)

---

## 🎯 Practice MCQs

1. Risk analysis kis model ka core hai? → **Spiral**
2. Good design: → **High cohesion, low coupling**
3. Cyclomatic complexity formula? → **E − N + 2P**
4. Sabse zyada maintenance kis type ki? → **Perfective**
5. Scrum me backlog kaun prioritize karta hai? → **Product Owner**
6. `git pull` = ? → **fetch + merge**
7. Filled diamond UML me? → **Composition**
8. HTTP 404? → **Not Found**; 403? → **Forbidden**
9. Flutter ki language? → **Dart**
10. GraphQL me data likhne ke liye? → **Mutation**
11. JWT ke kitne parts? → **3 (Header.Payload.Signature)**
12. PWA me offline support kaun deta hai? → **Service Worker**
13. Container aur VM me main fark? → Container **host OS kernel share** karta hai
14. Top-down integration testing me kya use hota hai? → **Stubs**

---

**⏭️ Next:** [07_Databases.md](07_Databases.md)
