# B12. Emerging Technologies + B13. Current Trends in ICT

---

# Part 1 — Emerging Technologies

## 1. Artificial Intelligence (AI)

### Fundamentals
- **AI** = machines ko insaan jaisi intelligence dena — learning, reasoning, problem solving, perception, language understanding
- **John McCarthy** coined "Artificial Intelligence" — **Dartmouth Conference, 1956** → "Father of AI"
- **Alan Turing** — "Computing Machinery and Intelligence" (1950), **Turing Test** (machine intelligent hai agar human usse insaan se alag na kar sake)
- **AI ⊃ Machine Learning ⊃ Deep Learning** (⊃ GenAI uses DL)
- AI winters (funding kam hone ke daur): 1970s, late 1980s

### Types of AI
**By capability:**
| Type | Meaning | Status |
|---|---|---|
| **Narrow / Weak AI (ANI)** | **Specific task** me expert | **Aaj ka saara AI** (Siri, chess, face recognition, ChatGPT bhi narrow-ish) |
| **General / Strong AI (AGI)** | Insaan jaisi general intelligence, koi bhi intellectual task | Research goal |
| **Super AI (ASI)** | Insaan se zyada intelligent | Hypothetical |

**By functionality:**
1. **Reactive machines** — memory nahi, sirf current input (**IBM Deep Blue** – beat Kasparov 1997)
2. **Limited memory** — past data se seekhte hain (self-driving cars, most current AI)
3. **Theory of mind** — emotions/intentions samjhe (research)
4. **Self-aware** — consciousness (hypothetical)

### AI Branches / Fields
Machine Learning, Deep Learning, **NLP** (Natural Language Processing), **Computer Vision**, **Robotics**, **Expert Systems** (rule-based – MYCIN, DENDRAL), Speech recognition, Fuzzy logic, Planning, Knowledge representation

### AI Applications
- **Healthcare:** diagnosis (X-ray, retina scans), drug discovery (**AlphaFold** – protein structure, Nobel 2024 Chemistry: Hassabis, Jumper + Baker)
- **Agriculture:** crop disease detection, yield prediction, **Kisan e-Mitra** (AI chatbot for PM-KISAN)
- **Governance:** chatbots, fraud detection, **Bhashini** (translation), **Digi Yatra** (facial recognition at airports)
- **Finance:** fraud detection, credit scoring, algorithmic trading
- **Education:** personalized learning; **Transport:** self-driving, traffic management; **Security:** surveillance, cyber threat detection
- **Customer service:** chatbots, virtual assistants (Siri, Alexa, Google Assistant)

### AI Governance & Responsible AI
- **Responsible AI principles:** **Fairness** (no bias), **Transparency**, **Accountability**, **Privacy**, **Safety & Security**, **Reliability**, **Inclusiveness**, Human oversight
- **NITI Aayog — "Responsible AI for All" (2021)** — 7 principles: safety & reliability, equality, inclusivity & non-discrimination, privacy & security, transparency, accountability, protection & reinforcement of positive human values
- **India AI Governance Guidelines** (MeitY, **Nov 2025**) — principle-based, "light-touch" approach *(verify latest)*
- **IndiaAI Safety Institute** (announced Jan 2025)
- **Global:**
  - **EU AI Act** — **world's first comprehensive AI law** (adopted 2024, in force **1 Aug 2024**, phased) — **risk-based**: **Unacceptable** (banned – social scoring), **High**, **Limited** (transparency), **Minimal**
  - **OECD AI Principles (2019)**, **UNESCO Recommendation on Ethics of AI (2021)**
  - **Bletchley Declaration** (UK AI Safety Summit, Nov 2023 – India signed), Seoul (2024), **Paris AI Action Summit (Feb 2025 – co-chaired by India & France)**; **India AI Impact Summit – Feb 2026, New Delhi**
  - **GPAI** (Global Partnership on AI) — India founding member (2020); India hosted GPAI Summit Dec 2023
  - US NIST AI Risk Management Framework (2023), **ISO/IEC 42001** (AI management system, 2023)
- **Issues:** **bias**, **deepfakes**, misinformation, privacy, job displacement, **hallucination**, IP/copyright, lack of explainability, energy use, security (prompt injection)

### AI Agents & Agentic AI
- **AI Agent** — system jo apne **environment ko perceive** kare (sensors/inputs), **decide** kare, aur goal ke liye **actions** le (actuators/tools)
  - Russell & Norvig agent types: **Simple reflex**, **Model-based reflex**, **Goal-based**, **Utility-based**, **Learning agents**
  - **PEAS** — Performance measure, Environment, Actuators, Sensors
- **Agentic AI** — LLM-powered systems jo **autonomously multi-step tasks plan & execute** karte hain — **tools use** (web search, code, APIs), **memory**, **reasoning/planning**, self-correction, kam human intervention
  - Examples: coding agents, research agents, customer service agents that complete transactions, browser/computer-use agents
  - **Multi-agent systems** — multiple agents milke kaam karein
  - Protocols: **MCP (Model Context Protocol)** — Anthropic (Nov 2024), tools/data ko LLMs se connect karne ka open standard; **A2A (Agent2Agent)** — Google (2025)
  - Risks: wrong actions, security (prompt injection), accountability → human-in-the-loop, guardrails
- **Generative AI vs Agentic AI:** GenAI content **generate** karta hai (response); Agentic AI **goal achieve** karne ke liye **actions** leta hai

### Explainable AI (XAI)
- AI ke **decisions/predictions ko insaan samajh sakein** — "**black box**" problem ka solution
- Kyun zaroori: trust, accountability, regulatory compliance (loan rejection ka reason), bias detection, debugging
- Techniques: **LIME** (Local Interpretable Model-agnostic Explanations), **SHAP** (SHapley Additive exPlanations), feature importance, attention maps, decision trees (inherently interpretable), counterfactual explanations
- **DARPA XAI programme (2017)**

## 2. Generative AI
- **GenAI** = AI jo **naya content create** kare — text, images, audio, video, code — training data ke patterns se
- **Models:**
  - **LLMs** — text (GPT, Claude, Gemini, Llama)
  - **Diffusion models** — images/video (Stable Diffusion, DALL·E, Midjourney, Sora, Imagen, Veo)
  - **GANs** (Generative Adversarial Networks – **Ian Goodfellow, 2014**) — **Generator vs Discriminator**; deepfakes
  - **VAEs** (Variational Autoencoders)
- **Multimodal models** — text + image + audio + video (GPT-4o, Gemini, Claude)

### Large Language Models (LLMs)
- **Transformer architecture** — Google paper **"Attention Is All You Need" (2017)** — **self-attention** mechanism
- **GPT** = **Generative Pre-trained Transformer** (OpenAI); **ChatGPT** launched **30 Nov 2022**
- **BERT** (Google, 2018) — encoder-only, understanding tasks
- **Training stages:** **Pre-training** (huge text, next-token prediction) → **Fine-tuning** (specific tasks, instruction tuning) → **RLHF** (Reinforcement Learning from Human Feedback) / Constitutional AI (Anthropic)
- **Key terms:**
  - **Token** — text ka chhota unit (~¾ word)
  - **Parameters** — model ke weights (billions/trillions)
  - **Context window** — ek baar me kitne tokens process (input + output)
  - **Temperature** — randomness (0 = deterministic, high = creative)
  - **Hallucination** — confident but **galat/fabricated** output
  - **Embeddings** — text ka numeric vector representation (semantic meaning)
  - **RAG (Retrieval-Augmented Generation)** — LLM ko external knowledge base/documents se relevant info **retrieve** karke answer — hallucination kam, up-to-date info
  - **Fine-tuning** vs **RAG** vs **prompt engineering**
  - **Open-weight models** (Llama, Mistral, DeepSeek) vs closed (GPT, Claude, Gemini)
  - **SLMs** (Small Language Models) — on-device
- **Popular LLMs:** GPT (OpenAI), **Claude (Anthropic)**, **Gemini** (Google), **Llama** (Meta), Mistral, **DeepSeek** (China), Grok (xAI), Copilot (Microsoft)
- **Indian LLMs/initiatives:** **BharatGen** (govt-funded multimodal LLM – IIT Bombay consortium), **Sarvam AI** (selected under IndiaAI Mission to build sovereign foundation model, 2025), **Krutrim** (Ola), **Hanooman** (BharatGPT), **Bhashini**, **AIKosh** (datasets)

### Prompt Engineering
- LLM se best output paane ke liye **effective prompts design** karna
- **Techniques:**
  - **Zero-shot** — bina examples ke task
  - **Few-shot** — kuch examples dekar
  - **Chain-of-Thought (CoT)** — "step by step" sochne ko kehna → reasoning better
  - **Role prompting** — "You are an expert..."
  - **System prompts**, clear instructions, context, output format specify (table, JSON), constraints
  - Iterative refinement, delimiters
- **Prompt injection** — malicious instructions se model ko manipulate karna (security risk); **jailbreaking**

### Applications, Limitations & Responsible Use
- **Applications:** content writing, code generation (GitHub Copilot), customer support chatbots, translation, summarization, education/tutoring, image/video creation, drug discovery, data analysis, govt citizen services (multilingual chatbots)
- **Limitations:** **hallucinations**, **bias**, **knowledge cutoff**, lack of true reasoning/understanding, data privacy leaks, **copyright/IP issues**, high compute & energy cost, deepfakes & misinformation, security (prompt injection), over-reliance
- **Responsible use:** human verification of outputs, don't share sensitive/personal/confidential data, disclose AI use, watermarking/labelling AI content (C2PA), follow organisational policy; **MeitY advisory (March 2024)** on AI models labelling/deepfakes; govt employees ko confidential data public AI tools me na daalne ki advisory (Finance Ministry, Feb 2025)

## 3. Machine Learning (ML)

### Fundamentals
- **Arthur Samuel (1959)** — "field of study that gives computers the ability to **learn without being explicitly programmed**"
- **Tom Mitchell** definition — Experience (E), Task (T), Performance (P)
- **ML workflow:** Data collection → Preprocessing → Feature engineering → **Train/Test split** (e.g., 80:20) → Model training → Evaluation → Deployment → Monitoring

### Learning Techniques
| Type | Data | Goal | Algorithms | Example |
|---|---|---|---|---|
| **Supervised** | **Labeled** (input + correct output) | Predict output | **Regression** (Linear) — continuous output; **Classification** (Logistic Regression, **Decision Tree**, **Random Forest**, **SVM**, **k-NN**, **Naive Bayes**) — categories | Spam detection, house price |
| **Unsupervised** | **Unlabeled** | Hidden patterns/structure | **Clustering** (**K-Means**, Hierarchical, DBSCAN), **Dimensionality reduction** (**PCA**), Association (**Apriori**) | Customer segmentation |
| **Semi-supervised** | Kuch labeled + zyada unlabeled | | | Medical images |
| **Reinforcement Learning** | **Rewards/penalties** via environment interaction (trial & error) | Maximize cumulative reward | **Q-learning**, Deep Q-Network, Policy gradients | **AlphaGo** (2016), robotics, games, self-driving |
| **Self-supervised** | Data se khud labels banana | | | LLM pre-training |

### Deep Learning
- **Artificial Neural Networks (ANN)** — neurons, layers (input, **hidden**, output), weights, **activation functions** (ReLU, Sigmoid, Tanh, Softmax), **backpropagation**, gradient descent
- **Perceptron** — Frank Rosenblatt (1958)
- **CNN (Convolutional Neural Network)** — **images/computer vision**
- **RNN / LSTM** — **sequential data** (time series, older NLP)
- **Transformers** — NLP, LLMs, vision (ViT)
- **"Godfathers of Deep Learning"**: **Geoffrey Hinton, Yann LeCun, Yoshua Bengio** (Turing Award 2018); **Nobel Physics 2024: Hopfield & Hinton** (neural networks)

### Key ML Concepts
- **Overfitting** (training data par bahut achha, new data par kharab — high variance) vs **Underfitting** (dono par kharab — high bias)
  - Overfitting fix: more data, regularization (L1/L2), dropout, cross-validation, simpler model, early stopping
- **Bias-variance tradeoff**
- **Evaluation metrics (classification):** **Accuracy**, **Precision** = TP/(TP+FP), **Recall/Sensitivity** = TP/(TP+FN), **F1-score** = 2PR/(P+R), **Confusion matrix**, ROC-AUC
- Regression metrics: MAE, MSE, RMSE, R²
- **Cross-validation** (k-fold)
- **Feature**, **label**, **training/validation/test set**, **hyperparameters** (learning rate, epochs)
- **Ensemble:** Bagging (Random Forest), Boosting (XGBoost, AdaBoost)
- Tools/libraries: **Python**, scikit-learn, **TensorFlow** (Google), **PyTorch** (Meta), Keras, Pandas, NumPy, Jupyter
- **MLOps** — ML models ka deployment & lifecycle management

### Applications
Recommendation systems (Netflix, Amazon), fraud detection, speech recognition, image recognition, medical diagnosis, predictive maintenance, credit scoring, weather forecasting, crop yield prediction

## 4. Blockchain Technology
- **Blockchain** = **decentralized, distributed, immutable digital ledger** — transactions **blocks** me record, har block pichhle block ke **hash** se linked (chain)
- **Satoshi Nakamoto** — **Bitcoin whitepaper (2008)**, Bitcoin launched **Jan 2009** (Genesis block)
- **Block structure:** data (transactions), **hash** of current block, **hash of previous block**, timestamp, **nonce**, Merkle root
- **Immutability:** ek block badlo → uska hash badlega → aage ki saari chain invalid

### Distributed Ledger Technology (DLT)
- Ledger ki copy **multiple nodes** par — koi central authority nahi; **blockchain = ek type of DLT**
- **Types of blockchain:**
  | Type | Access | Example |
  |---|---|---|
  | **Public (permissionless)** | Koi bhi join/read/write | Bitcoin, Ethereum |
  | **Private (permissioned)** | Ek organisation control | Hyperledger Fabric (enterprise) |
  | **Consortium / Federated** | Group of organisations | R3 Corda (banks), Energy Web |
  | **Hybrid** | Mix | |

### Smart Contracts
- **Self-executing code on blockchain** — conditions poori hone par **automatically execute** ("if-then")
- Concept: **Nick Szabo (1994)**; popularized by **Ethereum** (**Vitalik Buterin, 2015**), language **Solidity**
- Use: DeFi, insurance claims, supply chain, land registry, **NFTs**, DAOs (Decentralized Autonomous Organizations)

### Consensus Mechanisms
- Nodes ke beech **agreement** ki valid transaction kaunsi hai
| Mechanism | How | Used by | Note |
|---|---|---|---|
| **Proof of Work (PoW)** | **Mining** — complex puzzle solve (computational power) | **Bitcoin** | High energy |
| **Proof of Stake (PoS)** | **Validators** apne coins **stake** karte hain | **Ethereum** (since **"The Merge", Sept 2022**), Cardano | ~99.95% kam energy |
| **Delegated PoS (DPoS)** | Token holders delegates choose karein | EOS, Tron | |
| **Practical Byzantine Fault Tolerance (PBFT)** | Voting among known nodes | **Hyperledger Fabric** | Permissioned |
| Proof of Authority (PoA) | Approved validators | Private chains | |
| Proof of History | Timestamps | Solana | |
- **51% attack** — majority mining power control karke double spending

### Cryptography in Blockchain
- **Hashing (SHA-256** – Bitcoin; Keccak-256 – Ethereum) — block linking, integrity
- **Public-private key pairs** — wallet address (public key se), transactions sign (private key)
- **Digital signatures** (ECDSA)
- **Merkle tree** — transactions ka efficient verification

### Applications
- Cryptocurrency, **supply chain** traceability (food, pharma), **land records** (tamper-proof), **certificates verification** (educational degrees), healthcare records, voting, **trade finance**, identity, **CBDC** (e₹ uses DLT concepts)
- **India:** **National Blockchain Strategy (MeitY, 2021)**; **National Blockchain Framework — "Vishvasya" Blockchain Technology Stack (Sept 2024)**, **NBFLite** sandbox, **Praamaanik** (app verification); **Certificate Chain**, **Judiciary chain**, **Logistics chain**, **PDS chain** (NIC); state uses — land records, pharma supply chain
- **Gujarat:** blockchain pilots (e.g., GIFT City fintech, govt certificate verification) *(verify latest)*
- **India's crypto stance:** **30% tax on VDA (Virtual Digital Asset) income + 1% TDS** (Budget 2022); RBI cautious; crypto legal tender **nahi**
- **Bitcoin legal tender** first: **El Salvador (2021)**

## 5. Internet of Things (IoT)
- **IoT** = physical devices (**"things"**) with **sensors, software, connectivity** jo internet se data exchange karte hain
- Term coined: **Kevin Ashton (1999)**
- **IIoT** — Industrial IoT (Industry 4.0)

### IoT Architecture
**3-layer:**
1. **Perception (Sensing) layer** — sensors, actuators, RFID — data collect
2. **Network layer** — data transmit (Wi-Fi, cellular, LoRa, Zigbee, gateways)
3. **Application layer** — user-facing services (smart home app, dashboards)

**5-layer:** Perception → Transport → **Processing (middleware/cloud – storage, analytics)** → Application → **Business**
- Components: **Devices/sensors → Gateway → Cloud/Edge → Analytics → User interface**

### Sensors & Actuators
- **Sensors** (input – physical quantity measure): temperature (thermistor, DHT11), humidity, **motion (PIR)**, proximity (ultrasonic, IR), light (LDR), gas/smoke (MQ series), pressure, **accelerometer, gyroscope**, GPS, soil moisture, heart rate, camera
- **Actuators** (output – physical action): motors, relays, valves, LEDs, buzzers
- Hardware platforms: **Arduino** (microcontroller), **Raspberry Pi** (single-board computer), ESP8266/**ESP32** (Wi-Fi), NodeMCU

### IoT Communication Protocols
| Protocol | Type | Note |
|---|---|---|
| **MQTT** (Message Queuing Telemetry Transport) | **Publish-subscribe**, lightweight, over TCP | **Most popular IoT messaging**; broker-based (Mosquitto); port 1883/8883 |
| **CoAP** (Constrained Application Protocol) | Request-response (REST-like), **over UDP** | Constrained devices |
| AMQP | Message queuing | Enterprise |
| HTTP/REST, WebSockets | | |
| XMPP, DDS | | |
| **Zigbee** (802.15.4) | Low-power **mesh**, short range | Smart home |
| **Z-Wave** | Mesh, sub-GHz | Home automation |
| **BLE** (Bluetooth Low Energy) | Short range | Wearables |
| **LoRaWAN** | **Long range (km), low power** (LPWAN) | Smart city, agriculture |
| **NB-IoT / LTE-M** | Cellular LPWAN | Smart meters |
| **6LoWPAN** | IPv6 over low-power networks | |
| **RFID / NFC** | Very short range | Tags, payments |
| Wi-Fi, 5G (mMTC) | | |
| **Matter** | Smart home interoperability standard (2022) | |

### Edge Computing in IoT
- Data **device/gateway ke paas hi process** — **low latency**, bandwidth saving, privacy, offline operation; cloud ko sirf summarized data
- **Fog computing** — edge aur cloud ke beech intermediate layer

### Smart Applications
- **Smart Home** (smart lights, thermostats, Alexa), **Smart City** (smart parking, street lights, waste management, traffic, ICCC), **Smart Agriculture** (soil moisture sensors, automated irrigation, drones), **Healthcare** (wearables, remote patient monitoring), **Smart Grid / Smart Meters** (India: **Smart Meter National Programme**, RDSS – 25 crore smart prepaid meters), **Industrial IoT** (predictive maintenance), **Logistics** (fleet tracking), **Wearables** (smartwatch), **Connected vehicles**, **FASTag**
- **Challenges:** **security** (weak default passwords – **Mirai botnet 2016**), privacy, interoperability, power, scalability, data management
- India: **IoT Policy (draft 2015)**, **Centre of Excellence for IoT** (NASSCOM–MeitY–ERNET, Bengaluru, Gandhinagar too), **Code of Practice for Securing Consumer IoT (TEC, 2021)**

## 6. High Performance Computing (HPC) & Supercomputing
- **HPC** — **parallel processing** se complex problems ko bahut tez solve karna (clusters of many processors/GPUs)
- **Supercomputer** performance unit: **FLOPS** (Floating-point Operations Per Second) — GigaFLOPS (10⁹) → TeraFLOPS (10¹²) → **PetaFLOPS (10¹⁵)** → **ExaFLOPS (10¹⁸)** → ZettaFLOPS
- **Top500 list** — twice a year (June & Nov); **exascale** systems: **Frontier** (USA, 2022 – first exascale), **Aurora**, **El Capitan** (USA – No.1 as of Nov 2024/2025), JUPITER (Europe's first exascale, 2025)
- **Applications:** **weather forecasting & climate modelling**, drug discovery, genomics, oil & gas exploration, nuclear simulation, astrophysics, **AI model training**, materials science, crash simulation, cryptography
- **India:**
  - **C-DAC PARAM 8000 (1991)** — **India's first supercomputer** (Dr. **Vijay Bhatkar** – father of Indian supercomputing)
  - **National Supercomputing Mission (NSM)** — **2015**, **₹4,500 crore**, 7 years; jointly **MeitY & DST**, implemented by **C-DAC & IISc Bengaluru**; target 70+ HPC facilities; 3 phases (assembly → manufacturing components → indigenous design)
  - **PARAM Shivay** (IIT BHU, **2019 – first under NSM**), **PARAM Siddhi-AI** (C-DAC Pune, 2020), **PARAM Pravega** (IISc – largest academic), **PARAM Rudra** (Sept 2024 – 3 systems at Pune, Delhi, Kolkata, PM dedicated), **PARAM Ananta** (IIT Gandhinagar ⭐), **PARAM Utkarsh**
  - **Pratyush** (IITM Pune, 2018) & **Mihir** (NCMRWF Noida) — weather/climate; **Arka** & **Arunika** (Sept 2024 – IITM & NCMRWF, weather HPC)
  - **AIRAWAT** — AI supercomputer (C-DAC Pune), ranked in Top500 (2023)
  - Indigenous: **Rudra** server, **Trinetra** network, **AUM** processor (planned)

## 7. Quantum Computing
- Quantum mechanics ke principles (**superposition, entanglement, interference**) use karke computation
- **Qubit (Quantum bit)** — **0, 1, ya dono ek saath (superposition)** — classical bit sirf 0 ya 1
  - n qubits → **2ⁿ states** simultaneously
- **Superposition** — ek saath multiple states
- **Entanglement** — do qubits ka linked state; ek ko measure karo, doosre ka state turant pata (Einstein: "spooky action at a distance")
- **Decoherence** — environment ki wajah se quantum state ka toot jaana (major challenge) → near **absolute zero (−273 °C)** cooling
- **Quantum gates** (Hadamard, CNOT, Pauli-X); qubit types: superconducting (IBM, Google), trapped ions (IonQ), photonic, topological (Microsoft **Majorana 1**, 2025), neutral atoms
- **Quantum supremacy/advantage** — **Google Sycamore (2019)** – 53 qubits, 200 sec vs 10,000 years claim; **Google Willow chip (Dec 2024)** – 105 qubits, error correction milestone
- **Key algorithms:** **Shor's algorithm** (1994 – large numbers factorize → **RSA tod sakta hai**), **Grover's algorithm** (unstructured search √N speedup)
- **NISQ** (Noisy Intermediate-Scale Quantum) era

### Quantum Communication & Cryptography
- **Quantum Key Distribution (QKD)** — quantum principles se encryption keys share; **eavesdropping detect** ho jaata hai (observation state badal deta hai — **no-cloning theorem**); protocol **BB84** (Bennett & Brassard, 1984)
- **Quantum cryptography** — theoretically unbreakable communication
- **Post-Quantum Cryptography (PQC)** — classical algorithms jo quantum attacks se safe (NIST standards Aug 2024: **ML-KEM (Kyber)**, **ML-DSA (Dilithium)**, SLH-DSA)
- **"Harvest now, decrypt later"** threat
- China: **Micius** satellite (2016) – quantum communication
- **India:** **ISRO** free-space QKD demos, **DRDO**/**C-DOT** QKD, **IIT Delhi** entanglement-based QKD over 1 km (2024); **QNu Labs** (Bengaluru startup – QKD), first quantum-safe network trials

### National Quantum Mission (NQM)
- Approved **19 April 2023** by Union Cabinet; **₹6,003.65 crore**; period **2023–24 to 2030–31** (8 years); **DST** (Department of Science & Technology)
- **Goals:** **intermediate-scale quantum computers — 50–1000 physical qubits in 8 years** (20–50 in 3 yrs, 50–100 in 5 yrs, 50–1000 in 8 yrs); **satellite-based secure quantum communication** over 2000 km (ground stations), inter-city QKD; multi-node quantum networks; **quantum sensing** (magnetometers, atomic clocks); quantum materials
- **4 Thematic Hubs (T-Hubs):** **Quantum Computing – IISc Bengaluru**; **Quantum Communication – IIT Madras** (with C-DOT); **Quantum Sensing & Metrology – IIT Bombay**; **Quantum Materials & Devices – IIT Delhi**
- India 7th country with dedicated quantum mission (after US, Austria, Finland, France, Canada, China)
- **QpiAI** (Bengaluru) — India's first full-stack quantum computer **QpiAI-Indus (25 qubits, April 2025)**
- **Amaravati Quantum Valley** (Andhra Pradesh – IBM Quantum System Two) *(state initiatives — verify latest)*

### Applications
Drug discovery & molecular simulation, materials science, cryptography (breaking & securing), optimization (logistics, finance), AI/ML acceleration, weather modelling, secure communications

## 8. Spatial Computing
- **Spatial computing** — computers jo **3D physical space** samajh kar digital content ko real world ke saath blend karein (AR/VR/MR, sensors, computer vision, GIS); **Apple Vision Pro (2024)** – "spatial computer"
- **GIS (Geographic Information System)** — spatial/geographic data capture, store, analyze, visualize (layers: points, lines, polygons; **raster** vs **vector** data); India: **Bhuvan (ISRO)**, **PM GatiShakti**, BISAG-N; **National Geospatial Policy 2022**; GNSS – **NavIC** (India's regional navigation, 7 satellites)
- **Digital Twins** — physical object/process/system ka **real-time virtual replica**, sensors/IoT data se updated → simulation, monitoring, predictive maintenance
  - Examples: smart cities (**Varanasi**, Bengaluru digital twin projects), manufacturing, jet engines, healthcare; **NASA** (Apollo era concept); term popularized by Michael Grieves (2002)
- **Extended Reality (XR)** = AR + VR + MR
| | **AR** (Augmented Reality) | **VR** (Virtual Reality) | **MR** (Mixed Reality) |
|---|---|---|---|
| Kya | **Real world par digital overlay** | **Fully virtual / immersive** environment, real world block | Real + virtual **interact** karte hain (digital objects real world me anchored) |
| Device | Smartphone, smart glasses | **Headset** (Meta Quest, HTC Vive) | **Microsoft HoloLens**, Apple Vision Pro |
| Example | **Pokémon Go**, Snapchat filters, IKEA Place, Google Lens | Gaming, flight/surgery training simulations, virtual tours | Industrial design, remote assistance |
- **Metaverse** — persistent shared virtual worlds
- Applications: education & training, healthcare (surgery planning), defence training, tourism (virtual heritage tours), real estate, retail, manufacturing, gaming, urban planning

## 9. Emerging Digital Technologies
- **Edge Computing** — processing near data source; low latency (see Data Centre)
- **Robotics** — design, construction, operation of robots; **industrial robots**, **cobots** (collaborative robots), humanoids (Tesla Optimus, Figure), drones, surgical robots (**da Vinci**), RPA (**Robotic Process Automation** – software bots for repetitive tasks, e.g., UiPath); "robot" word – **Karel Čapek (1920 play R.U.R.)**; Isaac Asimov – 3 laws of robotics; India: ISRO **Vyommitra** (humanoid for Gaganyaan), **Drone Shakti**, **Namo Drone Didi**
- **5G / 6G** — 5G (see Networks); **6G** — expected ~**2030**, **terahertz (THz)** frequencies, ~**1 Tbps**, sub-ms latency, AI-native networks, holographic communication, integrated sensing; **India: Bharat 6G Vision (March 2023)**, **Bharat 6G Alliance (July 2023)**, target India to contribute **10% of global 6G patents**; ITU **IMT-2030**
- **Digital Identity** — Aadhaar, **DigiYatra** (facial recognition at airports, Dec 2022), **decentralized identity / self-sovereign identity (SSI)**, verifiable credentials, **APAAR ID**, ABHA
- **Future Technology Trends:** AI everywhere / agentic AI, quantum, **neuromorphic computing** (brain-inspired chips), **brain-computer interfaces (Neuralink)**, **6G**, autonomous vehicles, **green tech/sustainable computing**, space tech (satellite internet – Starlink, OneWeb), biotech + AI, **semiconductors** (2nm chips, India Semiconductor Mission – first "Made in India" chips 2025), **AR glasses**, **digital twins**, **Web3**

## 10. Federated Learning
- **Machine learning without centralizing data** — model **data ke paas jaata hai** (devices/organisations par locally train), sirf **model updates (weights/gradients)** central server ko bhejte hain → server **aggregate** karke global model banata hai (**FedAvg** algorithm)
- Introduced by **Google (2016–17)** — **Gboard** keyboard next-word prediction
- **Benefits:** **privacy** (raw data device par hi rehta hai), regulatory compliance (DPDP, GDPR), less bandwidth, uses distributed data
- **Types:** Horizontal (same features, different users), Vertical (same users, different features), Federated transfer learning; **Cross-device** (millions of phones) vs **Cross-silo** (few hospitals/banks)
- **Challenges:** communication cost, non-IID (heterogeneous) data, model poisoning attacks, inference attacks on updates → combine with differential privacy/secure aggregation
- Applications: **healthcare** (hospitals jointly train without sharing patient data), banking fraud detection, mobile keyboards, IoT, autonomous vehicles

## 11. Privacy Enhancing Technologies (PETs)
- Technologies jo **data ko use/analyze karne dein bina personal privacy compromise kiye**
| PET | Kaam |
|---|---|
| **Differential Privacy** | Data/results me **calibrated statistical noise** add — individual identify na ho sake (Apple, Google, **US Census 2020**); parameter **ε (epsilon)** |
| **Homomorphic Encryption** | **Encrypted data par directly computation** — decrypt kiye bina (Fully Homomorphic Encryption – Craig Gentry 2009) |
| **Secure Multi-Party Computation (SMPC/MPC)** | Multiple parties milke function compute karein **bina apna private input reveal kiye** (Yao's Millionaires' problem) |
| **Zero-Knowledge Proofs (ZKP)** | Prove karo ki statement true hai **bina underlying info reveal kiye** (e.g., age > 18 prove without DOB) — blockchain (zk-SNARKs) |
| **Federated Learning** | Data local, sirf model updates share |
| **Trusted Execution Environments (TEE)** / Confidential computing | Hardware-isolated secure enclaves (Intel SGX, ARM TrustZone) |
| **Anonymization / Pseudonymization** | Identifiers hataana / replace karna; k-anonymity, l-diversity |
| **Synthetic Data** | Real data jaisa artificially generated data |
| Data masking, tokenization | Sensitive fields hide |
| **Encryption** (E2EE) | |
- **India:** DPDP Act me privacy-by-design ko support; **Data Empowerment and Protection Architecture (DEPA)** – consent-based data sharing (Account Aggregator); **DEPA Training Framework** (privacy-preserving AI training, NITI/iSPIRT)
- Applications: healthcare research, census/statistics, financial data sharing, advertising, AI training

---

# Part 2 — B13. Current Trends & Recent Advancements in ICT

> ⚠️ Ye topic **current affairs** jaisa hai — exam se pehle ke **12 mahine** ki tech news padho. Neeche kuch important recent milestones hain (knowledge cutoff ke hisaab se) — **latest updates khud add karte raho.**

## Key Recent Milestones (2022–2026)
| Year | Event |
|---|---|
| **Oct 2022** | **5G launch in India** (IMC 2022, 1 Oct) |
| Nov 2022 | **ChatGPT** launched — GenAI boom |
| Dec 2022 | **e₹ (Digital Rupee)** retail pilot (RBI); **DigiYatra** launched |
| 2022 | **Bhashini** launched; **Data governance framework policy**; BBNL merged with BSNL |
| Mar 2023 | **Bharat 6G Vision** document |
| Apr 2023 | **National Quantum Mission** approved |
| Aug 2023 | **DPDP Act 2023**; **Chandrayaan-3** landing (23 Aug) |
| Sept 2023 | **G20 New Delhi** — DPI framework adopted |
| Dec 2023 | **Telecommunications Act 2023** (replaces Indian Telegraph Act 1885; USOF → **Digital Bharat Nidhi**; satellite spectrum administrative allocation) |
| Mar 2024 | **IndiaAI Mission** (₹10,371.92 cr); semiconductor fabs approved (Tata–PSMC **Dholera**, Gujarat) |
| 2024 | **EU AI Act** in force (Aug); **PARAM Rudra**, Arka & Arunika supercomputers (Sept); **Vishvasya blockchain stack**; Google **Willow** quantum chip (Dec); Nobel prizes for AI (Physics: Hopfield & Hinton; Chemistry: AlphaFold – Hassabis, Jumper + Baker) |
| Jan 2025 | **DeepSeek R1** (low-cost open model); **IndiaAI Safety Institute** announced; IndiaAI Mission ne foundation model proposals maange (April 2025 me **Sarvam AI** pehla selected startup) |
| Feb 2025 | **Paris AI Action Summit** (co-chaired by India) |
| 2025 | **India's first indigenous semiconductor chips** (from Micron Sanand/CG Semi pilot lines) *(verify)*; India delicensed lower **6 GHz** for Wi-Fi; **DPDP Rules 2025** notified (Nov); **India AI Governance Guidelines** (Nov); OWASP Top 10:2025; Agentic AI & MCP adoption wave |
| **Feb 2026** | **India AI Impact Summit, New Delhi** (first global AI summit in the Global South) |

## Trends to watch (har mahine update karo)
- **AI:** agentic AI, multimodal models, small/on-device models, AI regulation, AI in governance (chatbots in Gujarati — Bhashini), sovereign AI models (BharatGen, Sarvam), AI compute (IndiaAI GPUs)
- **Semiconductors:** India Semiconductor Mission 2.0, Gujarat (Dholera fab, Sanand ATMP units – Micron, CG Power, Kaynes)
- **Telecom:** 5G expansion/5G SA, satellite internet licences (Starlink, OneWeb, Jio-SES), 6G research, BharatNet Phase III
- **Cyber:** major breaches/ransomware, CERT-In advisories, DPDP Rules implementation, digital arrest scams & I4C actions
- **DPI:** UPI global expansion & new features, ONDC growth, ABDM, AgriStack, DigiLocker milestones
- **Quantum/HPC:** NQM progress, new PARAM systems, quantum startups
- **Gujarat tech:** GIFT City, Vibrant Gujarat tech MoUs, Gujarat AI/IT initiatives, data centre investments

---

## 🎯 Practice MCQs

1. "Artificial Intelligence" term kisne diya? → **John McCarthy (1956)**
2. Aaj ke saare AI systems kis type ke? → **Narrow AI**
3. AI ke decisions samjhaane wala field → **Explainable AI (XAI)**
4. Transformer paper ka naam → **"Attention Is All You Need" (2017)**
5. LLM ka confident galat answer → **Hallucination**
6. External documents se retrieve karke answer → **RAG**
7. "Step by step" reasoning prompt → **Chain-of-Thought**
8. Labeled data → **Supervised**; rewards → **Reinforcement**; K-Means → **Unsupervised (clustering)**
9. Training par achha, test par kharab → **Overfitting**
10. Bitcoin consensus → **Proof of Work**; Ethereum (2022 ke baad) → **Proof of Stake**
11. Self-executing code on blockchain → **Smart contract**
12. Publish-subscribe IoT protocol → **MQTT**; UDP-based → **CoAP**
13. Long range low power IoT → **LoRaWAN**
14. India ka pehla supercomputer → **PARAM 8000 (1991, C-DAC)**
15. NSM implemented by → **C-DAC & IISc**
16. Supercomputer performance unit → **FLOPS**
17. Qubit ki property jisme 0 aur 1 ek saath → **Superposition**
18. RSA ko tod sakne wala quantum algorithm → **Shor's**
19. National Quantum Mission outlay → **₹6,003.65 crore**; nodal → **DST**
20. Quantum Computing T-Hub → **IISc Bengaluru**
21. Real-world par digital overlay → **AR**; fully immersive → **VR**
22. Physical system ki real-time virtual copy → **Digital Twin**
23. Data device par, sirf model updates share → **Federated Learning**
24. Encrypted data par computation → **Homomorphic Encryption**
25. Bina info reveal kiye proof → **Zero-Knowledge Proof**
26. Statistical noise add karke privacy → **Differential Privacy**
27. World's first comprehensive AI law → **EU AI Act**
28. 6G ka expected timeline → **~2030**, THz bands

---

**🏁 Syllabus complete!** Wapas jao: [00_INDEX.md](00_INDEX.md)
