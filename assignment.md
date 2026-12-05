# Assignment 1: Prompt Design & Evaluation

## 1. Explain tokens, context windows, inference, and hallucinations.

**Tokens:** Tokens are the small units of text that an AI model processes. A token can be a word, part of a word, or a punctuation mark. AI models use tokens to understand input and generate responses.

**Context Window:** A context window is the maximum amount of information an AI model can process at one time. It includes the user's input, previous conversation, and the model's response.

**Inference:** Inference is the process of using a trained AI model to generate an answer or prediction based on the input provided by the user.

**Hallucinations:** Hallucinations occur when an AI model generates incorrect, misleading, or made-up information while presenting it as if it were true. Clear prompts and fact-checking can help reduce this problem.

## 2. Write prompts for summarization, extraction, classification, and question answering.

### A. Summarization Prompt
"Summarize the given text in approximately 100 words. Include only the main points and important information. Do not add information that is not present in the original text."

### B. Information Extraction Prompt
"Extract the person's name, age, email address, and location from the given text. Present the extracted information in a table. If any information is missing, write 'Not provided'."

### C. Classification Prompt
"Classify the given customer feedback into one of three categories: Positive, Negative, or Neutral. Provide the category and a short reason for your classification."

### D. Question Answering Prompt
"Answer the question using only the information provided in the given passage. Keep the answer clear and concise. If the passage does not contain the answer, state 'Information not available in the passage'."

## 3. Compare basic prompts with improved prompts on ten examples.

The following examples demonstrate how improved prompts provide clearer instructions and more structured outputs.

| No. | Task | Basic Prompt | Improved Prompt |
|---|---|---|---|
| 1 | Summarization | Summarize this text. | Summarize the text in 50 words, covering only the main points without adding new information. |
| 2 | Summarization | Explain this article briefly. | Write a 3-point summary of the article using simple language and preserve its important facts. |
| 3 | Extraction | Find details from this text. | Extract the name, age, and location and display them in a table. Use 'Not provided' for missing details. |
| 4 | Extraction | Get the dates. | Extract all dates from the passage in chronological order using DD-MM-YYYY format. |
| 5 | Classification | Is this review good or bad? | Classify the review as Positive, Negative, or Neutral and provide one sentence explaining the decision. |
| 6 | Classification | Identify the email type. | Classify the email as Work, Personal, Promotional, or Spam. Return only the category and a brief reason. |
| 7 | Question Answering | What is solar energy? | Using only the given passage, explain solar energy in 2–3 sentences. Do not include outside information. |
| 8 | Question Answering | Answer this question. | Answer the question using the supplied passage. If the answer is missing, state that it is not available. |
| 9 | General Explanation | Explain cybersecurity. | Explain cybersecurity in simple language for a beginner. Use three bullet points and one practical example. |
| 10 | Creative Writing | Write an email. | Write a professional email requesting leave for two days. Include a subject, greeting, reason, dates, and polite closing. |

**Comparison:**

Basic prompts usually provide general instructions and may produce incomplete or inconsistent results. Improved prompts specify the task, format, length, tone, and limitations. Therefore, improved prompts generally produce more accurate and useful responses.

## 4. Record correctness and instruction-following errors.

Correctness refers to whether the AI-generated information is factually accurate. Instruction-following refers to whether the model follows the requirements given in the prompt.

The following is an illustrative evaluation of the ten prompt examples.

| No. | Basic Prompt Correctness | Improved Prompt Correctness | Basic Prompt Errors | Improved Prompt Errors |
|---|---|---|---|---|
| 1 | Partial | Correct | Summary may be too long. | No major error observed. |
| 2 | Partial | Correct | Important points may be missed. | No major error observed. |
| 3 | Partial | Correct | Some details may be omitted. | Missing details handled clearly. |
| 4 | Partial | Correct | Dates may not be organized. | Dates follow the requested format. |
| 5 | Partial | Correct | Classification may be unclear. | Category and reason are provided. |
| 6 | Partial | Correct | Output may contain extra information. | Output follows the requested format. |
| 7 | Partial | Correct | Explanation may include unrelated details. | Answer stays within the passage. |
| 8 | Partial | Correct | Model may guess missing answers. | Missing information is identified. |
| 9 | Partial | Correct | Explanation may be too complex. | Beginner-friendly explanation is provided. |
| 10 | Partial | Correct | Email may miss important sections. | Required email sections are included. |

**Common errors observed:**

1. Providing information that was not requested.
2. Ignoring the specified word limit.
3. Missing important details from the input.
4. Using an incorrect output format.
5. Adding unsupported information.
6. Failing to identify missing information.

**Evaluation Conclusion:**

Improved prompts generally perform better because they provide specific instructions and expected output formats. However, even improved prompts can produce errors, so important information should always be checked.

*Note: The table is an illustrative evaluation. Actual correctness results should be recorded after running the prompts through an AI model and checking its outputs.*

## 5. Explain the difference between prompting, RAG, and fine-tuning.

### A. Prompting

Prompting is the process of giving instructions or questions to an AI model to guide its response. It does not require changing the model's internal parameters.

**Example:** Asking an AI model to summarize an article in 100 words.

**Advantages:**
- Easy to use.
- No additional model training required.
- Suitable for different tasks.

### B. RAG (Retrieval-Augmented Generation)

RAG is a technique that retrieves relevant information from an external knowledge source and provides it to an AI model before generating an answer.

**Example:** A college chatbot retrieves information from college documents and uses it to answer students' questions.

**Advantages:**
- Provides access to external and updated information.
- Helps generate answers based on specific documents.
- Reduces the need to train a model again when information changes.

### C. Fine-Tuning

Fine-tuning is the process of further training an already-trained AI model using a specific dataset so that it becomes better suited for a particular task or style.

**Example:** Fine-tuning an AI model using customer-support conversations to improve its customer-support responses.

**Advantages:**
- Adapts a model to specialized tasks.
- Can improve consistency and response style.
- Useful for domain-specific applications.

### Difference Between Prompting, RAG, and Fine-Tuning

| Feature | Prompting | RAG | Fine-Tuning |
|---|---|---|---|
| Meaning | Giving instructions to an AI model | Retrieving external information for the model | Further training an existing model |
| Training required | No | Usually no | Yes |
| External data | Provided in the prompt | Retrieved when needed | Often included in the training dataset |
| Main purpose | Guide model responses | Provide relevant knowledge | Adapt model behaviour |
| Example | Summarizing text | College information chatbot | Customer-support AI |

**Conclusion:**

Prompting guides an AI model using instructions, RAG provides relevant external information, and fine-tuning adapts a model through additional training. All three techniques help improve the usefulness of AI systems in different ways.