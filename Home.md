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

To be added 

Diagram of the architecture

Roles of each component

Tech philosophies: transparency, traceability, neutrality

## 3. pdf2qa

Purpose: Explain what pdf2qa does (extracting questions and answers from documents), its goals, and how it fits into the larger ecosystem.

Intro:

pdf2qa is a core tool that converts trusted source documents (e.g., PDFs) into question-answer pairs for use in knowledge verification.
This page explains the concept behind pdf2qa, the type of input it works with, the output it produces, and how it integrates with other TruthTech components.

Content Ideas:

Goals (structured knowledge, verifiability)

Supported input formats

How Q&A is generated (conceptually)

How output is stored/used

Examples (without deep code)

4. Library
Purpose: Describe the library as a storage and retrieval layer for verified knowledge.

Intro:

The Library serves as a trusted repository of structured, verified knowledge. It acts as both a backend for verified Q&A and a foundation for future reasoning tools.
This section outlines its structure, role in the ecosystem, and interaction with both input (like pdf2qa) and output (like the user-facing tools).

Content Ideas:

Concept of verified vs unverified knowledge

Metadata and trust markers

API concepts (not code, just endpoints and their use)

Privacy and integrity

5. Web Crawler
Purpose: Describe how the web crawler collects unverified content to be evaluated or compared with trusted data.

Intro:

The Web Crawler enables the TiiQu system to discover and monitor content across the web that may require validation or comparison against verified knowledge.
Here we explore the crawler’s purpose, the kind of content it captures, and how it supports the fight against misinformation.

Content Ideas:

Focus on transparency, not surveillance

Types of sites crawled

Use of metadata and context

Integration with the rest of the system

6. How It All Works Together
Purpose: Visualize and explain how pdf2qa, the Library, and the Web Crawler interconnect.

Intro:

Each component of TruthTech serves a unique role, but their real strength is in collaboration. This page provides a system-level view of how the tools interact to identify, verify, and make accessible trusted knowledge.

Content Ideas:

Architecture diagram

Flow: Ingestion → Structuring → Storage → Comparison

Use cases (fact-checking, content moderation, knowledge delivery)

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


