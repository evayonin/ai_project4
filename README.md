# Agentic AI System

A Python-based agentic AI system developed as part of an undergraduate Artificial Intelligence course.

The project explores how intelligent agents can interpret user requests, select appropriate tools, coordinate task execution and evaluate responses, with optional integration of local language models and NLP tools.

## Key Features

- Intent classification and task routing.
- Agent orchestration and tool selection.
- Structured communication between agents.
- Response evaluation using a critic agent.
- Confidence-based decision-making.
- Early and final fallback mechanisms.
- Short-term memory and context management.
- Optional LLM integration using Ollama.
- Optional sentiment analysis using Hugging Face.

## System Architecture

```mermaid
flowchart TD
    U[User Request] --> R[Router]
    R -->|Low Confidence| F[Fallback]
    R -->|Recognized Intent| O[Orchestrator]
    O --> T[Tool Selection and Execution]
    T --> C[Critic]
    C -->|Accepted| A[Final Response]
    C -->|Rejected| F
```

The diagram provides a simplified overview of the agentic workflow.

## Agentic Workflow

1. Receive and interpret a user request.
2. Identify the intent and evaluate routing confidence.
3. Select and execute the appropriate tool.
4. Evaluate the generated response.
5. Return the response or activate a fallback mechanism.
6. Maintain short-term context for subsequent interactions.

## AI and NLP Integration

The system includes optional integrations with:

- **Ollama:** local LLM integration using Llama 3.2 (1B).
- **Hugging Face:** model-based sentiment analysis.

Fallback mechanisms allow the system to handle situations where optional model integrations are unavailable.

## Design Principles

- Separation of responsibilities between agents.
- Modular tool selection and execution.
- Confidence-based routing and response evaluation.
- Graceful handling of unsupported requests and unavailable models.
- Context-aware interactions through short-term memory.

## Technologies

- Python
- Jupyter Notebook
- Ollama
- Llama 3.2
- Hugging Face
- Natural Language Processing (NLP)

## Getting Started

Clone the repository:

```bash
git clone https://github.com/evayonin/ai_project4.git
cd ai_project4
```

Install Jupyter Notebook if needed:

```bash
python -m pip install notebook
jupyter notebook
```

Open `agentic_ai_exercise.ipynb` and run the cells in order.

Optional model-based functionality requires the corresponding dependencies and model setup.

## Project Context

Developed as part of an Artificial Intelligence course during a B.Sc. in Computer Science at Ashkelon Academic College.

The concepts explored in this exercise were further developed in the final course project:

[Agentic Payment System](https://github.com/evayonin/agentic-payment-system)
