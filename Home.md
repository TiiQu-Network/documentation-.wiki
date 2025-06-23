Welcome to the TiiQu Network Wiki — your guide to the core components of
 **TiiQu's TruthTech**: technologies built to counter misinformation with transparency, traceability, and verified content.

This wiki explains the purpose, high-level architecture, and interactions between our key tools: pdf2qa, the Library, and the Web Crawler.
_For detailed implementation notes and source code explanations, please refer to our Confluence documentation._

***

## **2. TruthTech Overview**

### ## **Purpose:**
We believe freedom begins with the ability to think critically — and that requires access to reliable, verifiable information. Today’s flood of misinformation, amplified by misused emerging technologies, threatens that freedom. If we lose the ability to question and verify, future generations risk making decisions based on manipulation, not truth.

TruthTech exists to protect this freedom. It transforms complex knowledge into digestible insights, compares sources to identify consensus or contradiction, and empowers everyone to access, evaluate, and contribute to trustworthy information — for the benefit of all.

### Intro:

TruthTech is TiiQu's technology stack designed to fight misinformation by enabling traceable, verified knowledge.
This section provides an overview of our architecture and how each tool contributes to our mission — from ingesting and structuring data to enabling fact-checking and trustworthy access.


## 3. pdf2qa

Purpose: pdf2qa is a tool designed to automatically extract high-quality questions and answers from research documents, reports, and other structured texts. Its primary goal is to transform dense, complex information into accessible, question-based formats that enhance discoverability, understanding, and engagement. pdf2qa also operates as a web application, allowing users to:

transform text into bite-sized, fidelity-first information; and

publish eligible content directly to the Truth Library.

As part of a larger ecosystem focused on trustworthy, machine-readable knowledge, pdf2qa acts as a foundational layer—enabling systems like TruthLibrary and QUTII to build searchable, verified, and continuously updated Q&A libraries from credible sources.

**Intro:**

pdf2qa is a core tool that converts trusted source documents (e.g., PDFs) into question-answer pairs for use in knowledge verification.
This page explains the concept behind pdf2qa, the type of input it works with, the output it produces, and how it integrates with other TruthTech components.


## **4. Library**

**Purpose:** The QuTii Truth Library serves as a storage and retrieval layer for verified, machine-readable knowledge, built from high-quality Q&A content. It combines community-driven features—such as voting, commenting, and sharing—with socio-technical models that support the continuous review of dynamic truths. This approach ensures the library evolves to accurately reflect shared understanding and the reliability of models, fostering a living system of trusted information shaped by both human insight and algorithmic validation.

Intro:

The Library serves as a trusted repository of structured, verified knowledge. It acts as both a backend for verified Q&A and a foundation for future reasoning tools.
This section outlines its structure, role in the ecosystem, and interaction with both input (like pdf2qa) and output (like the user-facing tools).


## ### 5. Web Crawler

Purpose: The Web Crawler is designed to initially gather content from scientific research publishers, and later expand to include data from eligible partners through automated retrieval. By growing topic by topic and systematically assessing the trustworthiness of sources, the system evolves from academic foundations toward broader domains such as news. This progressive approach enables the creation of a multi-perspective, multi-sourced, pre-verified layer of correlated knowledge.

Intro:

The Web Crawler enables QuTii Truth Library to ingest automatically millions of pieces of research first and other sources later on. It enables every eligible entity to participate in shaping truth. 

Here we explore the crawler’s purpose, the kind of content it captures, and how it supports the fight against misinformation.


## 6. How It All Works Together

Purpose: This layer illustrates how pdf2qa, the QuTii Truth Library, and the Web Crawler work together to create a dynamic ecosystem of verified knowledge. pdf2qa transforms dense documents into structured Q&A, which are reviewed and published into the Truth Library. The Library serves as a living repository where community input and socio-technical models ensure continuous refinement and validation of information.  Meanwhile, the Web Crawler gathers verified content from scientific sources and beyond, feeding data into the system for scoring.  comparison and evaluation.  Together, these components form an intelligent loop—extracting, validating, and updating knowledge to reflect a reliable and evolving representation of shared truth.

Intro:

Each component of TruthTech serves a unique role, but their real strength is in collaboration. This page provides a system-level view of how the tools interact to identify, verify, and make accessible trusted knowledge.


7. Glossary / Key Concepts
Purpose: Define key terminology and concepts.

Intro:

This glossary provides definitions and explanations of key terms used across the TruthTech stack, ensuring a shared understanding of our principles, processes, and tools.

Content Ideas:

Trust markers

Verified knowledge

Fact extraction

Source credibility

QA pair, unstructured vs structured data


