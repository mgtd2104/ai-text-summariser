# AI Text Summarizer — NVIDIA NIM

## Project contents

```text
AI_Text_Summarizer_NVIDIA_NIM/
├── notebooks/
│   └── AI_Text_Summarizer_NVIDIA_NIM.ipynb
├── outputs/
├── .env.example
├── .gitignore
├── requirements.txt
└── README.md
```

## Requirements

- Python 3.10 or newer
- VS Code with the Python and Jupyter extensions, or Jupyter Notebook
- NVIDIA API key and access to the selected model endpoint

## Setup on Windows (VS Code)

1. Extract the ZIP.
2. Open the extracted project folder in VS Code.
3. Open the VS Code terminal in that folder.
4. Install dependencies:

   ```powershell
   pip install -r requirements.txt
   ```

5. Copy `.env.example` to `.env`.
6. Put your NVIDIA key in `.env`:

   ```env
   NVIDIA_API_KEY=your_nvidia_api_key_here
   ```

7. Open `notebooks/AI_Text_Summarizer_NVIDIA_NIM.ipynb`.
8. Select the Python environment where the dependencies were installed.
9. Run the notebook cells from top to bottom.

Do not share or upload your `.env` file.

## Model and API

- Provider: NVIDIA NIM
- Model ID: `nvidia/nemotron-3.5-bolt-e4b`
- API base URL: `https://integrate.api.nvidia.com/v1`
- Interface: OpenAI-compatible Chat Completions

The model endpoint must be available to your NVIDIA account. NVIDIA may apply rate limits or availability restrictions. If the service returns a temporary error or rate limit, wait before retrying.

## Features

- Accepts text input and produces a summary.
- Supports short, medium, long, and custom summary lengths.
- Rejects empty input and text longer than 20,000 characters.
- Generates summaries for five supplied examples.
- Evaluates each summary against its source for factual consistency.
- Exports examples and evaluation results as CSV files.

## Required deliverables

Run Sections 1–9 in the notebook. The generated CSVs will appear in `outputs/`:
- `five_summary_examples.csv`
- `factual_accuracy_evaluation.csv`

The factuality evaluation is model-assisted and should be manually reviewed before submission.
