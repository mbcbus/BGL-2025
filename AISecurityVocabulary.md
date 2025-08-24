# 🛡️ AI Security Vocabulary
A comprehensive glossary of essential terms to equip non-technical decision-makers with the language and concepts needed for securely integrating AI into business applications.

---

## 🔍 Core Concepts

- **Artificial Intelligence (AI)**  
  Systems designed to perform tasks that normally require human intelligence, including perception, reasoning, and decision-making.

- **Machine Learning (ML)**  
  A branch of AI where algorithms improve their performance on tasks by learning patterns from data rather than following explicit instructions.

- **Model**  
  The mathematical representation (often a set of parameters) produced by training an ML algorithm on a dataset, used to make predictions or decisions.

- **Training Data**  
  The dataset used to “teach” an AI model. Quality, representativeness, and cleanliness of this data directly influence model accuracy and security.

- **Inference**  
  The process of applying a trained AI model to new, unseen data to generate predictions or classifications.

- **Feature**  
  An individual measurable attribute or characteristic used as input to an AI model (e.g., age, transaction amount, pixel value).

---

## ⚠️ Security Risks & Threats

- **Data Drift**  
  Changes in the statistical properties of input data over time (e.g., new customer behaviors), leading to declining model accuracy if unaddressed.

- **Concept Drift**  
  A specific type of data drift where the actual relationship between inputs and outputs changes (e.g., market shifts), requiring model retraining.

- **Model Drift**  
  The combined effect of data and concept drift on a model’s performance, detectable via continuous monitoring.

- **Data Poisoning**  
  The act of injecting malicious, mislabeled, or low-quality samples into training data to corrupt a model’s behavior.

- **Model Poisoning**  
  A targeted attack, often in federated or distributed learning, where an adversary sends harmful updates to the shared model to introduce backdoors or degrade performance.

---

## 🦠 Attack Techniques

- **Adversarial Examples**  
  Intentionally altered inputs that appear normal to humans but cause AI models to make incorrect predictions (e.g., subtly modified images).

- **Membership Inference**  
  Techniques that allow attackers to determine whether a specific data point was part of a model’s training set, compromising privacy.

- **Model Inversion**  
  Reconstructing sensitive input data (like images or personal attributes) from model outputs or confidence scores.

- **Model Extraction**  
  Reverse-engineering an AI model by querying it repeatedly to replicate its functionality without access to the original training process.

- **Backdoor (Trojan) Attack**  
  Embedding a hidden trigger or “backdoor” during training so that the model behaves maliciously only when the trigger is present.

- **Evasion Attack**  
  Modifying inputs at inference time (e.g., obfuscating malware) to bypass detection by security-focused AI models.

- **Prompt Injection**  
  Crafting malicious prompts or inputs that manipulate generative AI (like large language models) to reveal private data or execute unwanted behaviors.

---

## 🛠️ Defense & Mitigation

- **Adversarial Training**  
  Improving model robustness by including adversarial examples during the training process.

- **Access Control**  
  Restricting who (users, services) can interact with AI models, APIs, and data pipelines through authentication and authorization.

- **Rate Limiting & Throttling**  
  Limiting the number of API calls or requests in a time window to reduce the risk of model extraction and denial-of-service attacks.

- **Input Sanitization**  
  Validating, cleaning, and filtering inputs to remove malicious or malformed data before feeding it into AI systems.

- **Anomaly Detection**  
  Monitoring model inputs and outputs in real-time to flag unusual patterns that could indicate an attack or drift.

- **Secure Enclaves & Confidential Computing**  
  Hardware-based environments that protect data and model execution even from the host operating system.

---

## 🗄️ Data Privacy & Protection

- **Differential Privacy**  
  A mathematical framework that adds carefully calibrated noise to datasets or model outputs to prevent leaking individual data points.

- **Homomorphic Encryption**  
  Encryption techniques that allow computations on encrypted data without decrypting it, preserving privacy throughout processing.

- **Federated Learning**  
  A decentralized approach where models are trained locally on user devices; only parameter updates are shared, keeping raw data private.

- **Data Anonymization & Pseudonymization**  
  Techniques to remove or mask personally identifiable information (PII) from data before use in AI systems.

- **K-Anonymity / L-Diversity / T-Closeness**  
  Privacy metrics ensuring that individual records cannot be distinguished or linked to sensitive attributes within anonymized datasets.

---

## 🔄 Lifecycle & Governance

- **Secure MLOps**  
  Integrating security best practices into the entire machine learning operations lifecycle, from data ingestion to model deployment and monitoring.

- **Audit Trail & Logging**  
  Maintaining tamper-evident records of data changes, model updates, and user interactions for forensic analysis and compliance.

- **Version Control**  
  Managing changes to data, model code, and configurations to ensure reproducibility and enable rollback in case of incidents.

- **Threat Modeling**  
  Systematically identifying potential risks, attack vectors, and mitigations for AI assets within your technology stack.

- **Compliance & Regulations**  
  Adhering to industry standards (e.g., GDPR, HIPAA, ISO/IEC 27001) and emerging AI-specific guidelines to manage legal and ethical obligations.

---

## 🚀 Emerging Trends & Technologies

- **Explainable AI (XAI)**  
  Techniques and tools that help stakeholders understand AI decisions, improving trust and facilitating error or bias detection.

- **AI Watermarking**  
  Embedding imperceptible signatures in model outputs or training data to prove ownership and detect unauthorized use.

- **Zero Trust Architecture**  
  A security model that assumes no implicit trust in any component, requiring continuous verification for access to AI resources.

- **Red Teaming & Purple Teaming**  
  Proactive security exercises where specialized teams simulate attacks (red) and work jointly with defenders (purple) to strengthen AI defenses.

- **AutoML Security Checks**  
  Built-in security and bias-detection modules within automated machine learning pipelines to continuously assess model risk.