# Handwritten homework grading

Can a large language model grade math homework the way a teacher does? This project builds a pipeline that sends
**a math question, a student's answer and the reference solution** to GPT on **Azure OpenAI**, and asks for a
**score from 1 to 5**, so the model's grades can be compared with the human ratings in the dataset.

The bigger goal, as the name says, is grading *handwritten* homework; this repository covers the grading step once
an answer is available as text. The project ran in four sprints in early 2024.

## How it works

```mermaid
flowchart LR
    D[(GHOSTS dataset<br/>math answers + human ratings)] --> P[GradingDataProcessor<br/>load, combine, clean]
    P --> C[StudentChatbot<br/>build prompts, few-shot examples]
    C --> A[ChatWithAzureGPT]
    A -->|1-5 score| R[responses + run info<br/>CSV / JSON]
    R --> E[compare with<br/>human ratings]
```

- **`dataproc`:** `GradingDataProcessor` loads the GHOSTS dataset (Frieder et al., *Mathematical Capabilities of
  ChatGPT*), where mathematicians rated model answers to questions from MATH, Munkres' *Topology*, olympiad problems and
  proofs. It merges the sub-datasets, checks the columns and plots rating and answer-length distributions.
- **`chatbot`:** `ChatWithAzureGPT` keeps the conversation and calls the Azure OpenAI deployment from a `.env`
  file. `StudentChatbot` turns every row into a prompt (question, student answer, correct answer). It can add
  few-shot examples, respects a rate limit, and writes the responses back to the dataframe, along with a JSON
  record of the run.
- **`notebooks/LLM-interaction`:** interactive grading sessions, and a cost estimate for a full run based on token
  counts.

The system prompt sets the model up as a high school math teacher (shortened):

```text
You are a math teacher on a high school and grade the students with a score from 1 to 5.
You will receive 3 values: the math question, the answer by the student, and the correct answer.
Your response should be a single integer between 1 and 5 indicating the student score.
```

## Setup

```console
pip install -e .
```

Create a `.env` file with your Azure OpenAI settings: `MODEL_ENDPOINT`, `MODEL_API_KEY`, `MODEL_API_VERSION`,
`MODEL_DEPLOYMENT` and `MODEL_TEMPERATURE` (see [`ChatWithAzureGPT.py`](handwrittenhomeworkgrading/chatbot/ChatWithAzureGPT.py)). Put the GHOSTS data in
`data/GHOSTS/raw_data`. See [docs/installation.md](docs/installation.md) for the full development setup.

## Team

Robin van der Wal and Wouter Haringhuizen.

## License

[MIT](LICENSE)
