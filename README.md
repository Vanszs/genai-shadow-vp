## Submission for Analog Devices' Vibe Coder-in-Residence. A GenAI agent that summarizes the job spec and generates a VP-style email, built using DeepSeek.


# GenAI Vibe Coder Application — Analog Devices

This project is a submission for the Vibe Coder-in-Residence role at Analog Devices.

## 🔧 What It Does

- Uses DeepSeek Chat model to:
  - Summarize the job description
  - Generate an introductory email as if written by the VP
- Outputs results to `output/job_summary.txt` and `output/intro_email.txt`

## 🧠 Architecture

1. One-shot prompts per task
2. Uses DeepSeek Chat API
3. Simple CLI format, can be extended into LangChain workflow or web agent

## 📦 Requirements

- Python 3.9+
- `deepseek` Python SDK
- Set environment variable `DEEPSEEK_API_KEY`

## ▶️ Run

```bash
export DEEPSEEK_API_KEY=your_key_here
python agent.py
```

## 📁 Output

- `output/job_summary.txt`
- `output/intro_email.txt`
