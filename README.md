Python Generative AI & LangChain Toolkit

An open-source collection of modular Python and LangChain workflows built as a practical reference and starter kit for Generative AI engineering.


Overview

Developers learning LLM orchestration often struggle to move from basic API calls to structured, multi-step pipelines. This repository bridges that gap with clean, reproducible implementations covering prompt engineering, structured data extraction, and modular LangChain workflows.

Key Features & Workflows

• Prompt Chaining & Orchestration: Modular multi-step chains built with modern LangChain patterns.
• Structured Outputs: Reliable schema enforcement and response parsing for downstream Python applications.
• Applied GenAI Tasks: Reproducible examples for text generation, summarization, and task automation.
• Beginner-Friendly Architecture: Self-contained scripts and notebooks designed to minimize boilerplate setup.

Getting Started


Prerequisites

• Python 3.10 or higher
• An API key for your preferred LLM provider (e.g., Anthropic, OpenAI, or local Ollama models)

Installation

1. Clone the repository:bash
git clone https://github.com/infinite-loopinfinite/Datheon_Python-_Generative_AI_-_LangChain_Internship.git
cd Datheon_Python-_Generative_AI_-_LangChain_Internship
Use code with caution.
2. Create and activate a virtual environment:bash
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate
Use code with caution.
3. Install dependencies:bash
pip install -r requirements.txt
Use code with caution.
4. Configure environment variables:
Create a .env file in the root directory and add your API key:env
ANTHROPIC_API_KEY=your_api_key_here
Use code with caution.

Contributing

Contributions, bug reports, and new workflow examples are welcome!
1. Fork the repository.
2. Create a feature branch (git checkout -b feature/new-workflow).
3. Commit your changes (git commit -m "Add new LangChain workflow").
4. Push to your branch (git push origin feature/new-workflow) and open a Pull Request.

License

This project is licensed under the Apache License 2.0 — see the LICENSE file for details.
