
# AFQAH | أَفْقَه

### Empowering Children with Autism Through AI-Powered Arabic Education

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![ALLaM](https://img.shields.io/badge/ALLaM-13B_Instruct-16803C?style=for-the-badge)
![IBM](https://img.shields.io/badge/IBM-watsonx.ai-054ADA?style=for-the-badge&logo=ibm)
![NLP](https://img.shields.io/badge/Arabic-NLP-2563EB?style=for-the-badge)
![Generative AI](https://img.shields.io/badge/Generative-AI-8957E5?style=for-the-badge)
![OpenCV](https://img.shields.io/badge/OpenCV-OCR-5C3EE8?style=for-the-badge&logo=opencv)
![Flask](https://img.shields.io/badge/Flask-000000?style=for-the-badge&logo=flask)
![Status](https://img.shields.io/badge/Status-Proof_of_Concept-orange?style=for-the-badge)

> Developed during the ALLaM Hackathon 2024, Saudi Arabia.

## Table of Contents

- [Project Overview](#project-overview)
- [Problem Statement](#problem-statement)
- [Project Objectives](#project-objectives)
- [Key Features](#key-features)
- [System Architecture](#system-architecture)
- [ALLaM Integration](#allam-integration)
- [Educational Dataset](#educational-dataset)
- [OCR Experiments](#ocr-experiments)
- [Technologies and Tools](#technologies-and-tools)
- [Repository Structure](#repository-structure)
- [Technical Challenges](#technical-challenges)
- [My Contributions](#my-contributions)
- [Future Improvements](#future-improvements)
- [Project Status](#project-status)

## Project Overview

AFQAH is an AI-powered educational prototype designed
to support Arabic language learning for children with
Autism Spectrum Disorder (ASD).

Developed during the ALLaM Hackathon 2024, the project
explores the potential of Arabic Large Language Models,
Natural Language Processing, Generative AI, and
Computer Vision to create accessible and engaging
educational experiences.

The prototype focuses on interactive educational
prompts, visual learning cards, Arabic vocabulary,
and supportive feedback.

At the core of the project is the ALLaM Large Language
Model, integrated through IBM watsonx.ai to support
Arabic language understanding and text generation.

## Problem Statement

Conventional educational resources may not adequately
address the diverse learning and communication needs
of children with autism.

AFQAH explores an AI-driven approach that combines
Arabic language processing with visual educational
materials and structured interactive activities.

The project aims to support inclusive Arabic education
through simple, visually engaging, and supportive
learning experiences.

## Project Objectives

- Support Arabic language learning for children with ASD.
- Explore domain-specific applications of the ALLaM LLM.
- Provide interactive visual educational materials.
- Generate supportive Arabic educational content.
- Extract and organize Arabic text from educational cards.
- Encourage learning through positive feedback.
- Explore personalized and accessible AI-assisted education.

## Key Features

### ALLaM-Powered Arabic Interaction

Integration of the ALLaM language model to support
Arabic educational prompts and text-generation tasks.

### Visual Educational Cards

Topic-based educational images designed to support
vocabulary development and concept recognition.

### Interactive Learning

Structured questions, educational prompts, and
supportive feedback for correct and retry responses.

### Arabic OCR and Image Labeling

Extraction of Arabic vocabulary from educational
images using optical character recognition.

### Structured Educational Content

Organized educational prompts and Arabic vocabulary
stored in JSON and text files.

### Educational Web Prototype

A proof-of-concept interface designed to demonstrate
the proposed interactive learning experience.

## System Architecture

The following diagram illustrates the conceptual
relationship between the project's main components.

```mermaid
flowchart TD
    A[Arabic Educational Input] --> B[Educational Prompts]
    B --> C[ALLaM 13B Instruct]
    C --> D[IBM watsonx.ai Integration]
    D --> E[Arabic Educational Response]

    F[Educational Images] --> G[Image Processing]
    G --> H[ArabicOCR / EasyOCR]
    H --> I[Arabic Text Extraction]
    I --> J[Structured Image Labels]

    E -.-> K[Educational Prototype]
    J -.-> K
    K --> L[Visual Learning Experience]
    L --> M[Supportive Feedback]
```

## ALLaM Integration

The project integrates the ALLaM Large Language Model
through the IBM watsonx.ai REST API.

IBM IAM authentication was used to obtain access tokens
and submit Arabic text-generation requests.

### Model Configuration

| Parameter | Configuration |
|---|---|
| Model | ALLaM 1 |
| Model ID | sdaia/allam-1-13b-instruct |
| Parameters | 13 Billion |
| Model Type | Instruction-tuned LLM |
| Platform | IBM watsonx.ai |
| Integration | REST API |
| Authentication | IBM IAM |
| Decoding Method | Greedy |

### Model Adaptation Experiments

During the hackathon, the team explored approaches
to adapting ALLaM for Arabic educational content
and domain-specific learning activities.

Due to technical and resource limitations, the
model adaptation experiments were not completed,
and formal post-training evaluation was not conducted.

The team therefore focused on presenting a functional
concept through an educational proof-of-concept.

No completed fine-tuning or post-training accuracy
is claimed.

## Educational Dataset

The educational materials cover a variety of
everyday topics intended to support Arabic
vocabulary and concept learning.

| Category | Example Vocabulary |
|---|---|
| Fruits | تفاح، فراولة، مانجو |
| Vegetables | جزر، خيار، بصل |
| Colors | أحمر، أزرق، أخضر |
| Animals | أسد، فيل، زرافة |
| Family Members | الأب، الأم، الأخ |
| Body Parts | عين، يد، قدم |
| Professions | طبيب، طيار، رسام |
| Transportation | سيارة، طائرة، حافلة |
| Clothing | فستان، معطف، قفاز |
| Daily Activities | يدرس، يمشي، يأكل |
| Communication | مرحبًا، شكرًا، صباح الخير |

Educational prompts are organized by topic and
include supportive feedback templates intended
to encourage participation.

## OCR Experiments

The project investigated Arabic Optical Character
Recognition to extract vocabulary from educational
images and associate recognized words with
their corresponding image files.

### OCR Approaches

- ArabicOCR
- EasyOCR

OpenCV was used for image processing, while
Matplotlib supported visual inspection.

### Experimental Outputs

| Component | Records |
|---|---:|
| Original Image Filenames | 199 |
| ArabicOCR Output Records | 200 |
| EasyOCR Output Records | 399 |

The output records include processed images and
repeated processing results. They do not represent
unique educational cards.

### Sample OCR Results

| Reference Word | ArabicOCR | EasyOCR |
|---|---|---|
| تفاح | تفاح | تفاح |
| رمان | رمان | دمان |
| جزر | جزر | جذر |
| ثلاجة | ثلاجة | ثلاجة |

The experiments highlighted several challenges:

- Arabic character recognition errors.
- Unwanted symbols and numerical characters.
- Incorrect word recognition.
- Repeated processing of output images.

Formal OCR accuracy was not established against
a manually verified ground-truth dataset.

## Technologies and Tools

| Category | Technologies |
|---|---|
| Programming Language | Python |
| Large Language Model | ALLaM 13B Instruct |
| Cloud AI Platform | IBM watsonx.ai |
| Authentication | IBM IAM |
| Natural Language Processing | Arabic NLP |
| Generative AI | LLM-Based Text Generation |
| Computer Vision | OpenCV, Pillow |
| Optical Character Recognition | ArabicOCR, EasyOCR |
| Web Development | Flask |
| API Integration | REST API, Requests |
| Visualization | Matplotlib |
| Data Formats | JSON, TXT |
| Development Environment | Jupyter Notebook, Google Colab |

## Repository Structure

The original project includes the following
educational configuration and dependency files.

| File | Description |
|---|---|
| prompts.json | Educational questions and feedback templates |
| names.txt | Arabic educational vocabulary |
| requirements.txt | Project dependencies |

Additional development experiments include
ALLaM API integration, Arabic OCR, and structured
image-labeling outputs.

## Technical Challenges

The project provided practical experience in addressing
several challenges associated with Arabic educational AI:

- Integrating Arabic Large Language Models.
- Exploring domain-specific model adaptation.
- Working with limited computational resources.
- Processing Arabic text embedded within images.
- Organizing visual educational datasets.
- Developing an educational proof-of-concept within
  hackathon constraints.

These challenges informed the team's decision to
prioritize prototype development and demonstration
over completing model training and formal evaluation.

## My Contributions

- Team leadership and project coordination.
- Contribution to the design and development of
  the educational AI prototype.
- Exploration of Arabic-focused LLM applications.
- Participation in the technical development process.
- Contribution to the hackathon prototype presentation.

## Responsible AI and Accessibility

AFQAH was developed with the goal of supporting
inclusive education through artificial intelligence.

Future development should prioritize:

- Child data privacy and parental consent.
- Age-appropriate educational content.
- Human review of AI-generated materials.
- Accessibility and individual learning needs.
- Evaluation with educational specialists.

The prototype is not a clinical assessment,
diagnostic, or therapeutic tool.

## Future Improvements

- Explore further ALLaM model adaptation.
- Evaluate model performance using appropriate metrics.
- Improve Arabic OCR recognition accuracy.
- Expand visual educational materials.
- Develop personalized learning pathways.
- Improve interface accessibility.
- Conduct structured usability testing with specialists.
- Further integrate language and visual learning modules.

## Project Status

**Hackathon Proof of Concept — 2024**

AFQAH represents an early-stage research and
development prototype created during the ALLaM
Hackathon 2024.

The project demonstrates the potential of Arabic
language models and visual educational technologies
in supporting inclusive education.

It is not a production-ready or clinically
validated educational application.

## Acknowledgments

Developed collaboratively by the AFQAH team during
the ALLaM Hackathon 2024.

Credit is shared among the project team members
and contributors.

---

*Artificial Intelligence for Inclusive Arabic Education.*
