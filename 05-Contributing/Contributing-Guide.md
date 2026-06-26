# Contributing Guide

Version: 0.1

Status: Community Document

Priority: High

---

# Welcome

Thank you for your interest in contributing to Damascus!

Damascus is an open-source project that aims to build a privacy-first, self-improving intelligence operating system.

Every contribution matters — whether it is code, documentation, bug reports, ideas, or feedback.

This guide will help you get started.

---

# Ways To Contribute

## Report Bugs

Found something that does not work right?

1. Check if the bug has already been reported in GitHub Issues
2. If not, create a new issue with:
   * What you expected to happen
   * What actually happened
   * Steps to reproduce the problem
   * Your environment (OS, Python version, etc.)

A good bug report saves everyone time.

---

## Suggest Features

Have an idea for something Damascus should do?

1. Check if it has already been suggested in GitHub Discussions
2. If not, create a new discussion with:
   * What the feature does
   * Why it would be useful
   * How it fits with Damascus's mission

Remember the Damascus decision framework:

Does it help Damascus become better at becoming better?

---

## Improve Documentation

Documentation is never finished.

You can help by:

* Fixing typos
* Clarifying confusing sections
* Adding examples
* Translating to other languages
* Writing tutorials

---

## Write Code

Ready to write code? Here is how.

---

# Code Contribution Process

## Step 1: Find Something To Work On

* Look for issues labeled `good-first-issue` for beginner-friendly tasks
* Look for issues labeled `help-wanted` for tasks we need help with
* Or propose your own idea in GitHub Discussions first

---

## Step 2: Set Up Your Environment

Follow the Development-Environment.md guide to get everything running locally.

---

## Step 3: Create A Branch

```bash
# Always branch from main
git checkout main
git pull origin main

# Create your branch
git checkout -b feature/your-feature-name
```

Branch naming:

* `feature/add-memory-search` — For new features
* `fix/workflow-crash-on-empty-input` — For bug fixes
* `docs/update-api-guidelines` — For documentation
* `refactor/simplify-event-bus` — For code improvements

---

## Step 4: Make Your Changes

Write your code following the code standards below.

Make sure to:

* Write tests for new code
* Update documentation if needed
* Keep changes focused (one feature per PR)

---

## Step 5: Test Your Changes

```bash
# Run all tests
pytest

# Run linting
ruff check .
ruff format --check .

# Run type checking
mypy damascus/
```

All tests must pass before submitting.

---

## Step 6: Commit Your Changes

Write clear commit messages:

Good:

```
feat: add semantic search to memory retrieval

Implement vector similarity search using Qdrant for the semantic
memory layer. Supports filtering by workspace and memory type.
```

```
fix: prevent workflow crash when model provider is unavailable

Add retry logic and fallback model selection when the primary
model provider returns a connection error.
```

Bad:

```
fixed stuff
```

```
wip
```

### Commit Message Format

```
type: short description

Longer description explaining what and why (not how).
```

Types:

* `feat` — New feature
* `fix` — Bug fix
* `docs` — Documentation changes
* `refactor` — Code restructuring (no behavior change)
* `test` — Adding or fixing tests
* `chore` — Build, CI, or tooling changes

---

## Step 7: Submit A Pull Request

Push your branch and create a PR on GitHub.

```bash
git push origin feature/your-feature-name
```

In your PR description, include:

* What the change does
* Why it is needed
* How to test it
* Any relevant issue numbers

---

## Step 8: Code Review

A maintainer will review your PR.

They may ask for changes. This is normal and helpful.

Common feedback:

* "Can you add a test for this case?"
* "This could be simpler — how about..."
* "Please update the docs for this change"

Be open to feedback. We are all building something together.

---

# Code Standards

## Python (Backend)

### Formatting

Use `ruff` for formatting:

```bash
ruff format .
```

### Linting

Use `ruff` for linting:

```bash
ruff check .
```

### Type Hints

All public functions must have type hints:

Good:

```python
async def get_workspace(workspace_id: str) -> Workspace:
    ...
```

Bad:

```python
async def get_workspace(workspace_id):
    ...
```

### Docstrings

All public classes and functions need docstrings:

```python
async def store_memory(
    content: str,
    memory_type: MemoryType,
    workspace_id: str,
) -> MemoryRecord:
    """Store a new memory record in the appropriate memory layer.

    Args:
        content: The memory content to store.
        memory_type: The type of memory (episodic, semantic, etc.).
        workspace_id: The workspace this memory belongs to.

    Returns:
        The created MemoryRecord with an assigned ID.

    Raises:
        WorkspaceNotFoundError: If the workspace does not exist.
    """
```

---

## TypeScript (Frontend)

### Formatting

Use Prettier:

```bash
npx prettier --write .
```

### Linting

Use ESLint:

```bash
npm run lint
```

### Types

Use TypeScript types for all props and return values.

No `any` types unless absolutely necessary.

---

## Tests

### What To Test

* Every public function should have at least one test
* Test normal cases and error cases
* Test edge cases (empty inputs, missing data, etc.)

### How To Write Tests

```python
# tests/unit/memory/test_semantic.py

import pytest
from damascus.memory.semantic import SemanticMemory

class TestSemanticMemory:
    async def test_store_and_retrieve(self):
        """Storing a memory should make it retrievable by similarity search."""
        memory = SemanticMemory()
        record = await memory.store("FastAPI is great for async APIs")
        results = await memory.search("best framework for async")
        assert len(results) > 0
        assert results[0].id == record.id

    async def test_search_returns_empty_for_irrelevant_query(self):
        """Searching for unrelated content should return no results."""
        memory = SemanticMemory()
        await memory.store("FastAPI is great for async APIs")
        results = await memory.search("how to bake a chocolate cake")
        assert len(results) == 0
```

---

# Architecture Guidelines

## Follow The Dependency Rules

See Project-Structure.md for the full rules.

Key rule: Core never imports from capabilities. Capabilities never import from each other directly.

---

## Use Interfaces

New subsystems should define interfaces before implementations:

```python
# Good: interface first
class MemoryProvider(ABC):
    @abstractmethod
    async def store(self, content: str) -> MemoryRecord: ...

    @abstractmethod
    async def search(self, query: str) -> list[MemoryRecord]: ...

# Then implementation
class QdrantMemoryProvider(MemoryProvider):
    async def store(self, content: str) -> MemoryRecord: ...
    async def search(self, query: str) -> list[MemoryRecord]: ...
```

---

## Use Events For Cross-System Communication

Do not import one subsystem from another. Use the Event Bus:

```python
# Good: use events
await event_bus.publish("WorkflowCompleted", {"workflow_id": wf_id})

# Bad: direct import
from damascus.evolution import check_for_improvement
```

---

# Review Process

## Who Reviews

* At least one maintainer must approve every PR
* For architecture-level changes, two maintainers must approve
* Security-related changes require security-focused review

## Review Criteria

* Does the code work correctly?
* Are there sufficient tests?
* Does it follow the code standards?
* Does it follow the architecture guidelines?
* Is the documentation updated?
* Is the change focused (not too large)?

## Response Time

We aim to review PRs within 3 business days.

If your PR has not been reviewed, feel free to ping the maintainers.

---

# Governance

## Decision Making

* Small changes: Approved by one maintainer
* Medium changes: Discussed in PR, approved by two maintainers
* Large architectural changes: Discussed in GitHub Discussions first, then RFC process

## Maintainers

Maintainers are responsible for:

* Reviewing PRs
* Maintaining code quality
* Guiding architectural decisions
* Helping new contributors

---

# Code Of Conduct

Be kind. Be respectful. Be constructive.

We are building something together. Everyone is welcome regardless of experience level, background, or identity.

Rules:

* Treat everyone with respect
* Give constructive feedback
* Accept constructive feedback graciously
* Focus on the work, not the person
* No harassment, discrimination, or personal attacks

---

# Getting Help

* GitHub Discussions — For questions and ideas
* GitHub Issues — For bugs and feature requests
* Documentation — For learning how Damascus works

Do not be afraid to ask questions.

Every expert was once a beginner.

---

# Key Insight

Open source is not just about code.

It is about community.

The best contributions are often not the most complex ones.

A clear bug report, a well-written test, a fixed typo in documentation — these things matter enormously.

Damascus grows because people care enough to contribute.

Thank you for being one of those people.
