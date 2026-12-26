# LangChain Crash Course

Hands-on notebooks covering core LangChain concepts—from basic setup and model integrations to tools, messages, structured outputs, and middleware.

## Topics Covered

All notebooks are located in the `updatedlangchain/` directory:

| # | Notebook | Topic |
|---|----------|-------|
| 1 | `1-langchainintro.ipynb` | LangChain introduction and core building blocks |
| 2 | `2-Models Integration.ipynb` | Integrating and configuring LLM providers |
| 3 | `3-tools.ipynb` | Defining and binding tools to models |
| 4 | `4-messages.ipynb` | Working with message types and conversation history |
| 5 | `5-structuredoutput.ipynb` | Enforcing structured outputs from LLMs |
| 6 | `6-middleware.ipynb` | Using middleware to customize agent execution |

## Project Structure

```text
LC/
├── updatedlangchain/
│   ├── 1-langchainintro.ipynb
│   ├── 2-Models Integration.ipynb
│   ├── 3-tools.ipynb
│   ├── 4-messages.ipynb
│   ├── 5-structuredoutput.ipynb
│   └── 6-middleware.ipynb
├── main.py
├── pyproject.toml
├── requirements.txt
├── uv.lock
├── .python-version
├── .gitignore
└── README.md
