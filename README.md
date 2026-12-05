# AI Internship Project – Prompt Engineering & AI Text Summarization

## Project Overview

This repository contains the assignments and mini-project completed as part of an AI internship.

The work focuses on understanding prompt engineering concepts, designing and evaluating effective prompts, and developing an AI-powered text summarization system using an existing language model through NVIDIA NIM.

## Internship Tasks

### Assignment 1: Prompt Design & Evaluation

This assignment focuses on understanding and applying prompt engineering techniques.

**Topics covered:**
- Tokens, context windows, inference, and hallucinations.
- Designing prompts for summarization, information extraction, classification, and question answering.
- Comparing basic prompts with improved prompts using ten examples.
- Recording correctness and instruction-following errors.
- Understanding the differences between prompting, Retrieval-Augmented Generation (RAG), and fine-tuning.

**Learning Outcome:**

Understanding how prompt structure and clear instructions influence AI-generated responses, accuracy, and instruction-following behaviour.

### Mini Project 1: AI Text Summarizer

The objective of this mini-project is to develop a Python-based text summarization system using an existing text-generation model.

**Required Features:**
- Accept text input and generate a short summary.
- Support user-requested summary lengths.
- Handle empty and excessively long inputs.
- Evaluate five examples for factual accuracy.

**Implementation:**

The project uses NVIDIA NIM to access an existing language model through an OpenAI-compatible API.

## Technologies Used

| Technology | Purpose |
|---|---|
| Python | Main programming language |
| Jupyter Notebook | Development and execution |
| NVIDIA NIM | AI model API |
| Nemotron 3.5 Bolt E4B | Text generation model |
| OpenAI Python SDK | API communication |
| Pandas | Data handling and CSV export |
| python-dotenv | Environment variable management |

## Model and API Configuration

- **Provider:** NVIDIA NIM
- **Model:** `nvidia/nemotron-3.5-bolt-e4b`
- **API Base URL:** `https://integrate.api.nvidia.com/v1`
- **Interface:** OpenAI-compatible Chat Completions API

An NVIDIA API key is required to access the model.

## Project Structure

```text
AI_Text_Summarizer_NVIDIA_NIM/
│
├── notebooks/
│   └── AI_Text_Summarizer_NVIDIA_NIM.ipynb
│
├── outputs/
│   ├── five_summary_examples.csv
│   └── factual_accuracy_evaluation.csv
│
├── .env
├── .env.example
├── .gitignore
├── assignment.md
├── README.md
└── requirements.txt
```

## Installation and Execution

### Requirements
- Python 3.10 or newer
- Visual Studio Code
- Python and Jupyter extensions
- NVIDIA API key

### Steps

1. Open the project folder in VS Code.
2. Open the integrated terminal.
3. Install the dependencies:

```powershell
pip install -r requirements.txt
```

4. Create a `.env` file in the project root.
5. Add your NVIDIA API key:

```env
NVIDIA_API_KEY=your_nvidia_api_key_here
```

6. Open the notebook:

```text
notebooks/AI_Text_Summarizer_NVIDIA_NIM.ipynb
```

7. Select the correct Python kernel.
8. Run the notebook cells in order.

**Note:** Never share or upload your `.env` file because it contains your private API key.

## Output and Evaluation

The notebook generates two CSV files inside the `outputs` directory.

**1. five_summary_examples.csv**

Contains five sample input texts and their corresponding AI-generated summaries.

**2. factual_accuracy_evaluation.csv**

Contains the model-assisted factual accuracy evaluation results for the generated summaries.

The evaluation results should be reviewed to identify unsupported information or factual errors.

## Learning Outcomes

Through these internship tasks, the following skills are developed:

- Understanding fundamental concepts of Generative AI and Large Language Models.
- Writing effective prompts for different AI applications.
- Evaluating AI responses for correctness and instruction-following.
- Working with existing language models through APIs.
- Developing a Python-based AI application.
- Handling user inputs and validating data.
- Evaluating generated summaries for factual consistency.
- Saving and organizing project results using CSV files.

## Conclusion

This internship work combines theoretical understanding of prompt engineering with practical implementation of an AI-based text summarization application.

The assignments provide an understanding of how to communicate effectively with AI models, while the mini-project demonstrates the integration of an existing language model into a working Python application using NVIDIA NIM.