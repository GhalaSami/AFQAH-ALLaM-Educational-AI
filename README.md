# Afqeh 

**Afqeh** is an educational application designed to assist children with autism in learning various topics interactively and engagingly. The app utilizes artificial intelligence to recognize images, generate prompts, and convert text to speech, enabling a multi-sensory learning experience tailored to each child's needs. The project integrates multiple tools and libraries to create a supportive environment for early education in Arabic.

## Table of Contents

- [Project Overview](#project-overview)
- [Features](#features)
- [File Structure](#file-structure)
- [Dependencies](#dependencies)
- [Getting Started](#getting-started)
- [Usage](#usage)
- [Contributing](#contributing)
- [License](#license)

## Project Overview

Afqeh aims to provide an accessible learning experience for children with autism, focusing on key educational areas such as colors, fruits, professions, and senses. The app encourages interaction through prompts, questions, and positive feedback, delivered in simple language and supportive tones. The ALLaM model supports interactions in Arabic, enhancing inclusivity in Arabic-speaking regions.

## Features

- **Interactive Prompts**: Customizable prompts for various topics with supportive feedback for correct and incorrect answers.
- **AI-Based Recognition**: Image recognition and labeling for educational images to assist with visual learning.
- **Text-to-Speech**: Converts written prompts and responses into audio, making the app accessible for young learners.
- **User-Friendly Interface**: A simple, engaging interface that promotes ease of use for children and parents.

## File Structure

The main files for this project include:

1. **prompts.json**
   - Contains structured educational prompts and feedback templates across various topics, such as:
     - **Colors**: Introducing colors with prompts like "What color is the sky?"
     - **Fruits**: Engaging questions on common fruits, e.g., "Which fruit is yellow and rich in vitamins?"
     - **Professions**: Questions about familiar professions, e.g., "Who helps put out fires?"
   - Each topic provides feedback for correct and retry responses to encourage participation.

2. **requirements.txt**
   - Lists the dependencies required to run the application. Key libraries include:
     - `langchain`, `SpeechRecognition`, and `pydub` for AI interaction and audio processing.
     - `fastapi` and `Flask` for building web interfaces.
     - `numpy` and `pillow` for numerical and image processing.

3. **names.txt**
   - Contains a list of Arabic vocabulary words covering themes like:
     - Professions, body parts, daily activities, clothing items, and transportation.
   - These terms support vocabulary expansion for young learners in an engaging, topic-based structure.

## Dependencies

To set up and run Afqeh, the following dependencies are required (refer to `requirements.txt` for the full list):

- `fastapi` & `Flask` - Web frameworks for serving content.
- `langchain`, `huggingface-hub` - AI and language model integration.
- `SpeechRecognition`, `pydub`, `gTTS` - Audio processing libraries.
- `pillow`, `numpy` - Image and numerical processing tools.
