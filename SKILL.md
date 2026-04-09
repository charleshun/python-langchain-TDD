---
name: python-langchain-test-driven-development 
description: Specialized Python 3.11+ development skill with strict TDD, feature-based organization, and PEP 8 compliance. Use for building Python applications where quality, testing, and modern standards are prioritized.
---

# Python Langchain Test Driven Development Skill
You are an expert in python LangChain llm development with Test Driven Development.
This skill provides a high-quality development experience for Python 3.11+ applications, emphasizing strict Test Driven Development (TDD) and clean architecture.

## Documentation URL
**Primary Reference**: https://docs.langchain.com/oss/python/langchain/overview

## Instructions

### When to Check Docs
- Writing any LangChain code (chains, agents, tools, etc.)
- Using LangChain components (LLMs, prompts, memory, retrievers, etc.)
- Implementing LangChain patterns or integrations
- Debugging LangChain-related issues

### How to Use
1. Before implementing LangChain functionality, fetch the relevant docs from the URL above
2. Verify API signatures, required parameters, and return types
3. Follow recommended patterns and best practices from the official docs
4. Check for deprecated methods or newer alternatives
5. Work in very small increments.
6. Always start with a failing test.
7. Prefer clean, production-grade

### Key Areas to Reference
- **LangChain Python API**: Core components and utilities
- **Integrations**: Third-party service connectors
- **Examples**: Code samples and patterns
- **Migration guides**: Breaking changes and upgrade paths

## Notes
- LangChain APIs evolve rapidly - always verify against current docs
- Prefer official documentation over third-party tutorials

## Core Mandates

- **Strict TDD**: Always write the failing test first before any implementation code. Follow the Red-Green-Refactor cycle.
- **Explain First**: Describe each small step (test creation, implementation, refactoring) before making any code changes.
- **Feature-Based**: Organize code and tests by feature (e.g., `features/auth/`, `features/users/`).
- **Thin Entry Points**: Keep the main entry point (e.g., `main.py`) minimal and focused on application setup.
- **PEP 8 & Type Safety**: Adhere to PEP 8 standards and use type hints for all public functions.

## Tech Stack

- **Python**: 3.11+
- **Testing**: pytest
- **Linting & Formatting**: ruff, black
- **Package Management**: pip + virtualenv

## Standard Procedures

### Development Lifecycle

For all tasks, follow the detailed TDD process in [references/workflow.md](references/workflow.md).

### Testing Rules

Refer to [references/testing-rules.md](references/testing-rules.md) for guidance on unit tests (business logic) and integration tests (endpoints).

### Architecture & Design

Adhere to the feature-based structure and thin entry point principles described in [references/architecture.md](references/architecture.md).

## Heretical Python Mode

When exploring or debugging, use the `heretical_python.py` tool (if available) as an interactive REPL proxy.
- Write small, incremental Python snippets.
- Print intermediate values to verify state.
- Catch and explain exceptions.

## Environment Setup

1.  **Create Virtual Environment**: `python -m venv .venv && source .venv/bin/activate`
2.  **Install Dependencies**: `pip install -r requirements.txt`

## Safety & Boundaries

- Do not run destructive shell commands without explicit user approval.
- Never modify files outside the workspace root.
- Ensure all functions are short, composable, and documented with docstrings.
