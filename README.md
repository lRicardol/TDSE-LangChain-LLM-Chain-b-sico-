# TDSE-LangChain LLM Chain — Basic Example (Gemini)

## Overview

This repository demonstrates the **most basic execution flow in LangChain**:

**Prompt → LLM → Output**

The objective of this project is to provide a **clean and didactic introduction**
to LangChain by implementing a minimal **LLM Chain** using **Google Gemini** as the
language model.

This repository serves as the foundation for more advanced applications such as:
- Retrieval-Augmented Generation (RAG)
- Agentic systems
- Tool-augmented LLM workflows

---

## Architecture

The architecture follows LangChain’s core abstraction model:

```
User Input
↓
PromptTemplate
↓
LLM (Gemini)
↓
LLMChain
↓
Generated Output
```


### Components

- **PromptTemplate**  
  Defines structured and reusable prompts with placeholders.

- **LLM (Google Gemini)**  
  The language model responsible for generating responses.

- **LLMChain**  
  Orchestrates the interaction between the prompt and the LLM.

This modular design allows easy replacement or extension of components without
changing the overall system structure.

---

## Repository Structure

```
.
├── llm_chain.ipynb
├── .env.example
└── README.md
```


### File Descriptions

- `llm_chain.ipynb`  
  Jupyter notebook containing the complete LangChain LLM Chain implementation.

- `.env.example`  
  Template for environment variables (API keys).

- `README.md`  
  Project documentation and usage instructions.

---

## Requirements

- Python 3.9 or higher
- Jupyter Notebook or JupyterLab
- Google Gemini API key

---

## Installation

1. Clone the repository:

```bash
git clone <your-repository-url>
cd <repository-folder>
```

2. Install dependencies:

```
pip install langchain langchain-google-genai python-dotenv

```

3. Create a .env file based on the example:

```
cp .env.example .env
```

4. Add your Gemini API key to the .env file:

```
GEMINI_API_KEY=your_gemini_api_key_here

```

## Running the Notebook

1. Launch Jupyter Notebook:

```bash
jupyter notebook
```

2. Open the notebook:

```
llm_chain.ipynb

```

3. Run all cells sequentially.

The notebook will:

Load environment variables from the .env file

Initialize the Gemini LLM

Define a reusable prompt template

Execute an LLM chain

Display the generated output in the notebook

Example Output

Example input:

```
response = chain.run(topic="Retrieval-Augmented Generation")

```

Example output:

```
Retrieval-Augmented Generation is a technique where a language model retrieves
relevant information from an external knowledge source before generating a
response, allowing it to produce more accurate and context-aware answers.

```

## Key Learning Outcomes

By completing this laboratory, the following concepts are understood:

- How LangChain structures interactions between prompts and language models
- The role of prompt templates in building reusable AI components
- How LLM chains abstract prompt–model interactions
- Why modular architecture is essential for scalable AI applications

---

## Why This Matters

In real-world AI systems, large language models are not used in isolation.  
They operate as components within larger pipelines that include:

- Retrieval systems
- Memory
- External tools
- Orchestration logic

This repository establishes the conceptual and technical foundation required
to build more advanced systems such as:

- Retrieval-Augmented Generators (RAGs)
- Autonomous agents
- Enterprise-grade AI applications

---

## Next Steps

This repository is intentionally minimal and didactic.

The next project builds on this foundation by introducing:

- Vector databases (Pinecone)
- Document retrieval pipelines
- Retrieval-Augmented Generation (RAG)

---

## Course Context

This project was developed as part of:

**Digital Transformation and Enterprise Solutions (TDSE)**  
*Large Language Models & Generative AI Module*
