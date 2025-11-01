# LiteLLM Integration Examples

This project demonstrates how to integrate various LLM providers (OpenAI, Groq, Ollama) using LiteLLM as a unified interface. It includes examples of direct API calls and using the LiteLLM proxy.

We will also cover integrations with:
- **LiteLLM SDK** for accessing models directly
- **LiteLLM Proxy** for managing multiple LLM providers
- **LangSmith** for observability
- **Guardrails** for validation

## Features

- OpenAI API integration
- Groq API integration
- Ollama local LLM integration
- LiteLLM proxy setup and usage
- LangSmith integration for observability

## Prerequisites

- Python 3.12+
- [uv](https://github.com/astral-sh/uv) - Fast Python package installer and resolver
- Ollama (for local LLM support)
- Required API keys from:
  - OpenAI
  - Groq
  - LangSmith
  - LiteLLM Proxy
  - Guardrails

## Installation

1. Clone the repository:
```shell
git clone <repository-url>
cd litellm-langsmith-guardrailsai
```

2. Set up environment variables:

```shell
cp .env.example .env
```

Edit `.env` file and add your API keys:

```env
OPENAI_API_KEY="sk-proj-xxxxxxxx"
GROQ_API_KEY="gsk_xxxx"
LANGSMITH_API_KEY="lsv2_xxxxxx"
LITELLM_PROXY_API_KEY="sk-xxxx"
GUARDRAILSAI_API_KEY="xxxxx"
```

3. Install dependencies using uv:

```shell
uv sync # Creates virtual env and install all the packages
```

Or if you want to install the packages yourself, follow these steps.

```shell
# Create and activate virtual environment
uv venv
source .venv/bin/activate  # On Unix/macOS
.venv\Scripts\activate     # On Windows

# For adding new packages
uv add package_name    # Adds a single package
```

Note: `uv sync` ensures reproducible installations by using exact package versions, which is recommended for consistent development environments.

4. Create a new kernel for the project:

```shell
uv run python -m ipykernel install --user --name=litellm-langsmith-guardrailsai

# Optional: Activate the kernel
uv run python -m ipykernel use litellm-langsmith-guardrailsai
# Ctrl+Z to exit

# Remove the kernel
pkill -f ipykernel
jupyter kernelspec uninstall litellm-langsmith-guardrailsai
```
