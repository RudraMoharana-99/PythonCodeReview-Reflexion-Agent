# Python Code Review Reflexion Agent

An AI-powered Python code review system built with **LangGraph**, **LangChain**, **Anthropic Claude**, and **Pyright**.

The project reviews a Python file across four independent dimensions—**security, performance, readability, and correctness**—then synthesizes the results into a single final review. A LangGraph reflexion loop carries a compressed lesson from each iteration into the next review pass.

> **Important:** This project performs iterative review/reflection. It does **not** automatically modify or repair the source code being reviewed.

---

## 1. What This Project Does

The agent accepts a Python source file and runs four specialist critics:

| Dimension | Implementation | Purpose |
|---|---|---|
| Security | Claude Sonnet 4.5 | Detect vulnerabilities such as `eval`, command injection, hardcoded secrets, unsafe deserialization, path traversal, and weak cryptography |
| Performance | Claude Sonnet 4.5 | Identify algorithmic complexity, blocking I/O, memory problems, redundant computation, and performance anti-patterns |
| Readability | Claude Haiku 4.5 | Review naming, function complexity, documentation, comments, and magic values |
| Correctness | Pyright | Perform deterministic static analysis for type/structural issues and undefined names |

A **Revisor** then combines the four verdicts, calculates the overall score deterministically, prioritizes findings by severity, and asks Claude to produce:

- An executive summary
- A one-sentence compressed reflection

That reflection becomes **verbal memory** for the next iteration.

---

## 2. High-Level Architecture

```mermaid
flowchart TD
    A[Python Source File] --> B[CLI main.py]
    B --> C[LangGraph]

    C --> D[Dispatch]

    D -->|Parallel| S[Security Critic]
    D -->|Parallel| P[Performance Critic]
    D -->|Parallel| R[Readability Critic]
    D -->|Parallel| K[Correctness Critic]

    S -->|Verdict| V[Critic Verdicts]
    P -->|Verdict| V
    R -->|Verdict| V
    K -->|Verdict| V

    V --> X[Revisor]
    M[Verbal Memory] --> S
    M --> P
    M --> R
    M --> X

    X --> F[FinalReview]
    F --> M

    F --> G{Router}
    G -->|Score >= 8| E[END]
    G -->|Critical finding| D
    G -->|Score < 8| D
    G -->|3 iterations reached| E
```

### Core execution pattern

```text
Input Python file
       |
       v
   LangGraph
       |
       +---- Security --------+
       |                      |
       +---- Performance -----+
       |                      |
       +---- Readability -----+--> Revisor --> FinalReview
       |                      |                  |
       +---- Correctness -----+                  v
                                              Router
                                                |
                              +-----------------+----------------+
                              |                 |                |
                           PASS >= 8       Needs review       Max 3
                              |                 |                |
                             END             LOOP              END
```

---

## 3. Reflexion Mechanism

The project implements a lightweight **verbal reflexion loop**.

Each iteration produces a `compressed_reflection` such as:

```text
The code's primary risk is unsafe user-controlled execution combined with
weak input validation.
```

That reflection is stored in:

```python
verbal_memory: list[str]
```

On the next iteration, the critics receive the previous reflections through their prompts.

### Important distinction

This is **not an automatic code-repair loop**.

The current loop is:

```text
Review
  ↓
Reflect
  ↓
Remember lesson
  ↓
Review the same code again with previous lessons
```

It is not:

```text
Review
  ↓
Generate patch
  ↓
Apply patch
  ↓
Review patched code
```

Therefore, repeated iterations can improve contextual reasoning through memory, but they do not change the target source file.

---

## 4. Critic Design

### 4.1 Security Critic

File:

```text
critics/security.py
```

Model:

```text
Claude Sonnet 4.5
```

The security prompt checks for:

- `eval` / `exec`
- Unsafe imports
- `os.system`
- `subprocess(..., shell=True)`
- SQL injection
- Command injection
- Template injection
- Hardcoded credentials
- Unsafe `pickle`
- Unsafe YAML loading
- Path traversal
- Weak cryptography
- Insecure randomness

Security findings use four severity levels:

```text
critical
high
medium
low
```

---

### 4.2 Performance Critic

File:

```text
critics/performance.py
```

Model:

```text
Claude Sonnet 4.5
```

The critic looks for:

- O(n²)+ algorithms
- Nested loops
- Inefficient data structures
- Blocking I/O
- Excessive memory usage
- Redundant computation
- Missing caching opportunities
- Inefficient string construction
- Unnecessary materialization of iterators

The prompt explicitly prioritizes meaningful scalability problems over micro-optimizations.

---

### 4.3 Readability Critic

File:

```text
critics/readability.py
```

Model:

```text
Claude Haiku 4.5
```

The critic evaluates:

1. Naming clarity
2. Function length and complexity
3. Docstrings/comments
4. Magic numbers and unexplained constants

Haiku is used here because the task is primarily pattern-oriented and less judgment-heavy than security review or synthesis.

---

### 4.4 Correctness Critic

File:

```text
critics/correctness.py
```

Implementation:

```text
Pyright
```

**No LLM is used for correctness.**

The implementation creates a temporary Python file and invokes:

```text
pyright --outputjson
```

The JSON diagnostics are converted into the project's `Finding` schema.

Selected Pyright rules such as:

```text
reportUndefinedVariable
reportMissingImports
reportInvalidSyntax
reportGeneralTypeIssues
```

are escalated to `critical`.

This provides a deterministic/static-analysis component alongside the LLM-based critics.

---

## 5. Revisor

File:

```text
revisor.py
```

The Revisor is responsible for synthesizing the four critic outputs.

### Responsibilities

It:

1. Collects all findings.
2. Sorts findings by severity.
3. Groups findings by dimension.
4. Calculates the overall score.
5. Uses Claude to generate the executive summary.
6. Uses Claude to generate the compressed reflection.
7. Carries the reflection into the next iteration.

### Overall score

The configured weights are:

```text
Security      35%
Correctness   30%
Performance   20%
Readability   15%
```

Formula:

```text
Overall =
    Security × 0.35
  + Correctness × 0.30
  + Performance × 0.20
  + Readability × 0.15
```

The Python implementation calculates this deterministically rather than asking the LLM to calculate it.

This is an important design choice because deterministic aggregation is more reproducible and auditable.

---

## 6. LangGraph Orchestration

File:

```text
graph.py
```

The graph contains these logical stages:

```text
START
  ↓
dispatch
  ↓
 ┌───────────────┬────────────────┬────────────────┬─────────────────┐
 │               │                │                │
Security     Performance      Readability      Correctness
 │               │                │                │
 └───────────────┴────────────────┴────────────────┴─────────────────┘
                              ↓
                           revise
                              ↓
                           router
                         /        \
                      LOOP        END
```

### Parallel fan-out

The `Send` API is used to dispatch the same review state to four critics:

```python
Send("security_critic", state)
Send("performance_critic", state)
Send("readability_critic", state)
Send("correctness_critic", state)
```

This allows the four dimensions to execute independently.

### Fan-in

Each critic writes its verdict into:

```python
critic_verdicts
```

A LangGraph reducer called `merge_verdicts` combines concurrent writes.

---

## 7. Routing and Stop Conditions

The current configuration is:

```python
MAX_ITERATIONS = 3
PASSING_SCORE = 8
```

The router follows this logic:

### Stop

The graph ends when:

- The overall score is at least `8`, or
- The maximum of `3` iterations is reached.

### Continue

The graph continues when:

- A critical finding exists, or
- The overall score is below `8`.

A critical finding therefore forces another review iteration unless the safety cap has already been reached.

---

## 8. State Model

File:

```text
schemas.py
```

The main state is:

```python
AgentState
```

It contains:

```text
code
critic_verdicts
verbal_memory
iterations
final_review
```

### Finding

Represents one issue:

```text
line_number
description
severity
suggestion
```

### Verdict

Represents one critic's result:

```text
dimension
score
findings
reflection
```

### FinalReview

Represents the synthesized result:

```text
summary
overall_score
prioritized_findings
findings_by_dimension
compressed_reflection
```

Pydantic models enforce structured output contracts between the LLM components and the rest of the application.

---

## 9. Project Structure

```text
python-code-review-reflexion-agent/
│
├── main.py                    # CLI entry point
├── graph.py                   # LangGraph orchestration
├── revisor.py                 # Final synthesis and deterministic aggregation
├── memory.py                  # Verbal-memory formatting
├── schemas.py                 # Pydantic models and LangGraph state
│
├── critics/
│   ├── __init__.py
│   ├── security.py             # Security LLM critic
│   ├── performance.py          # Performance LLM critic
│   ├── readability.py          # Readability LLM critic
│   └── correctness.py          # Pyright-based correctness critic
│
├── tests/
│   ├── clean_1_code.py         # Clean example
│   ├── brok.py                 # Deliberately broken/insecure example
│   └── semi.py                 # Mixed-quality example
│
├── graph.png                   # Generated LangGraph visualization
├── pyproject.toml              # Project/dependency configuration
├── uv.lock                     # Locked dependency versions
├── .python-version             # Python version selection
├── .gitignore                  # Ignores secrets/environment artifacts
├── .env                        # Local secrets/configuration — DO NOT COMMIT
└── README.md
```

### Generated/local files

The repository may also contain:

```text
.venv/
__pycache__/
*.pyc
```

These are environment or generated artifacts and should not be committed.

---

## 10. Requirements

The project requires:

- Python `>=3.11`
- `uv`
- Anthropic API access
- LangChain Anthropic integration
- LangGraph
- Pydantic
- Pyright
- python-dotenv

Dependencies are declared in:

```text
pyproject.toml
```

and locked in:

```text
uv.lock
```

---

## 11. Environment Configuration

The application uses `python-dotenv` and calls:

```python
load_dotenv()
```

The expected environment variables are:

```text
ANTHROPIC_API_KEY
LANGSMITH_TRACING
LANGSMITH_ENDPOINT
LANGSMITH_API_KEY
LANGSMITH_PROJECT
```

### Security requirements

**Never commit `.env` to Git.**

The project already contains:

```gitignore
.env
```

in `.gitignore`.

Use a safe template such as:

```text
.env.example
```

containing placeholders only:

```env
ANTHROPIC_API_KEY=your_anthropic_api_key
LANGSMITH_TRACING=false
LANGSMITH_ENDPOINT=https://api.smith.langchain.com
LANGSMITH_API_KEY=your_langsmith_api_key
LANGSMITH_PROJECT=python-code-review-reflexion-agent
```

Do not put real API keys in `.env.example`, README files, source code, screenshots, logs, or Git history.

> The supplied project archive contained a real `.env`. Its secret values are intentionally not reproduced in this README.

If the real `.env` has ever been committed to a public or shared Git repository, rotate the affected credentials.

---

## 12. Installation

### 12.1 Clone/open the project

```bash
cd python-code-review-reflexion-agent
```

### 12.2 Install dependencies with uv

```bash
uv sync
```

This creates/uses the project's virtual environment and installs the dependencies described by `pyproject.toml` and `uv.lock`.

### 12.3 Configure environment variables

Create:

```text
.env
```

and populate it with your local credentials.

Do not commit this file.

---

## 13. Run a Code Review

The CLI entry point is:

```text
main.py
```

Run:

```bash
uv run python main.py tests/brok.py
```

For the clean example:

```bash
uv run python main.py tests/clean_1_code.py
```

For the mixed-quality example:

```bash
uv run python main.py tests/semi.py
```

The CLI prints:

- Overall score
- Summary
- Number of findings per dimension
- Prioritized findings
- Severity
- Line number
- Suggested remediation
- Compressed reflection

---

## 14. Example Review Flow

For:

```text
tests/brok.py
```

the agent is expected to encounter deliberately problematic constructs such as:

```python
password = "admin123"
```

and:

```python
print(eval(user_input))
```

as well as undefined-name/correctness problems and nested-loop performance issues.

The purpose of these files is to exercise different critics rather than represent production application code.

---

## 15. Generate the Graph Diagram

`graph.py` contains a standalone section that attempts to generate the LangGraph visualization.

Run:

```bash
uv run python graph.py
```

The generated diagram is written to:

```text
graph.png
```

---

## 16. Standalone Critic Execution

Each critic contains a small `__main__` smoke-test section.

For example:

```bash
uv run python critics/security.py
```

```bash
uv run python critics/performance.py
```

```bash
uv run python critics/readability.py
```

```bash
uv run python critics/correctness.py
```

The correctness critic does not require an LLM/API call; the other LLM-backed critics require the appropriate Anthropic configuration.

---

## 17. Design Decisions

### LLM + deterministic hybrid

The architecture intentionally does not use an LLM for everything.

```text
LLM:
- Security
- Performance
- Readability
- Natural-language synthesis

Deterministic:
- Correctness static analysis
- Finding prioritization
- Dimension grouping
- Overall score calculation
- Iteration cap
- Pass/fail routing
```

This improves reproducibility and reduces unnecessary LLM responsibility.

### Model specialization

The project uses stronger reasoning capacity for:

```text
Security
Performance
Final synthesis
```

and a lower-cost model for:

```text
Readability
```

This is a cost/quality trade-off.

### Structured outputs

Critics return Pydantic `Verdict` objects rather than unstructured prose.

This gives downstream graph nodes a predictable contract.

---

## 18. Evaluation Test Corpus

The repository contains three representative inputs.

### `tests/clean_1_code.py`

Demonstrates relatively clean code:

- Type annotations
- Named constant
- Focused function
- Docstring
- Straightforward computation

### `tests/brok.py`

Contains intentionally problematic examples:

- Hardcoded password
- Nested loops
- `eval`
- Undefined variable
- Undefined function

### `tests/semi.py`

Contains a mixture of good and bad practices:

- Good constants
- Good class design
- Good functions
- Hardcoded credentials
- Nested loops
- `eval`
- Undefined variable

This provides a small manual regression corpus for validating whether each critic detects the intended class of issue.

---

## 19. Limitations

### 19.1 No automatic patch generation

The system identifies issues but does not generate/apply code fixes.

### 19.2 Reflexion does not modify the target

Subsequent iterations review the same source code while receiving previous reflections.

Therefore, the system should not be described as a self-healing code agent.

### 19.3 LLM-based critics are non-deterministic in practice

Even with:

```python
temperature=0
```

LLM output should not be treated as mathematically deterministic.

The deterministic parts of the system are explicitly kept in Python where reproducibility matters.

### 19.4 Static analysis scope

Pyright provides valuable correctness/type diagnostics, but it is not a complete semantic correctness oracle.

### 19.5 Small evaluation corpus

The current repository contains only a few hand-crafted test files. A production evaluation system should use a substantially larger labeled corpus and objective metrics.

### 19.6 No persistence across executions

The verbal memory exists inside the graph execution state. It is not currently persisted to an external database or durable memory store.

### 19.7 No human-in-the-loop approval stage

The current implementation produces the final review directly. There is no approval/rejection workflow before returning the result.

---

## 20. Production Improvements

The current project is a strong prototype for demonstrating multi-agent/reflexion concepts. For production use, consider:

### Code repair loop

Add:

```text
Critics
  ↓
Revisor
  ↓
Patch Generator
  ↓
Sandbox
  ↓
Tests / Pyright / Security checks
  ↓
Re-review
```

The generated patch should never be blindly applied.

### Human-in-the-loop

Add an approval gate before:

- Applying generated patches
- Running potentially dangerous code
- Merging changes

### Sandboxed execution

Never execute untrusted submitted Python code directly in the application process.

Use an isolated sandbox/container with:

- CPU limits
- Memory limits
- Timeouts
- Network restrictions
- Filesystem isolation

### Better evaluation

Track:

- Precision/recall of findings
- False-positive rate
- Severity accuracy
- Score calibration
- Critic agreement
- Iterations to convergence
- Token usage
- Latency
- Cost per review
- Critical-issue miss rate

### Observability

LangSmith can be used to trace:

- Graph executions
- Individual critic calls
- Revisor calls
- Latency
- Token usage
- Failures
- Iteration behavior

### Persistent memory

If long-term learning is required, move beyond the current in-memory `list[str]` and use a controlled persistent memory strategy.

---

## 21. Security Checklist

Before pushing this project to GitHub:

- [ ] `.env` is listed in `.gitignore`
- [ ] No API key appears in source code
- [ ] No credentials appear in README
- [ ] No credentials appear in test files
- [ ] No secrets appear in screenshots
- [ ] No secrets appear in logs
- [ ] Git history has been checked for leaked credentials
- [ ] Previously exposed credentials have been rotated
- [ ] `.env.example` contains placeholders only

Useful check:

```bash
git status
```

and:

```bash
git check-ignore .env
```

The second command should report that `.env` is ignored.

---

## 22. Troubleshooting

### `ModuleNotFoundError`

Synchronize the environment:

```bash
uv sync
```

Then run through `uv`:

```bash
uv run python main.py tests/brok.py
```

### `ANTHROPIC_API_KEY` errors

Verify that `.env` exists in the project root and contains the required key.

Do not print the key to the terminal.

### Pyright unavailable

The correctness critic has graceful degradation. If Pyright cannot be executed, it returns a score of `5` and reports that correctness could not be fully verified.

Install/sync dependencies with:

```bash
uv sync
```

### Review takes time

The system runs four critics and then a synthesis step. LLM-backed critics can therefore introduce noticeable latency.

The CLI currently indicates an expected duration of roughly:

```text
30–60 seconds
```

depending on model/API latency and the number of reflexion iterations.

---

## 23. Key Files at a Glance

| File | Responsibility |
|---|---|
| `main.py` | CLI interface |
| `graph.py` | LangGraph orchestration and routing |
| `schemas.py` | Pydantic contracts and graph state |
| `memory.py` | Reflexion memory formatting |
| `revisor.py` | Synthesis, prioritization, score aggregation |
| `critics/security.py` | Security analysis |
| `critics/performance.py` | Performance analysis |
| `critics/readability.py` | Readability analysis |
| `critics/correctness.py` | Pyright correctness analysis |
| `tests/brok.py` | Broken/insecure test input |
| `tests/semi.py` | Mixed-quality test input |
| `tests/clean_1_code.py` | Clean test input |
| `pyproject.toml` | Project/dependency metadata |
| `uv.lock` | Locked dependencies |
| `.env` | Local secrets/configuration; never commit |

---

## 24. End-to-End Summary

The complete execution can be summarized as:

```text
Python File
    ↓
CLI
    ↓
LangGraph State
    ↓
Parallel Specialist Critics
    ├── Security → Claude Sonnet 4.5
    ├── Performance → Claude Sonnet 4.5
    ├── Readability → Claude Haiku 4.5
    └── Correctness → Pyright
    ↓
Structured Verdicts
    ↓
Revisor
    ├── Deterministic score
    ├── Deterministic prioritization
    ├── Deterministic grouping
    ├── LLM summary
    └── LLM compressed reflection
    ↓
Verbal Memory
    ↓
Router
    ├── PASS → END
    ├── CRITICAL → NEXT ITERATION
    ├── SCORE < 8 → NEXT ITERATION
    └── MAX 3 → END
```

The central architectural idea is a **hybrid multi-critic review system**: use specialized agents where semantic judgment is valuable, use static analysis and deterministic Python logic where correctness and reproducibility matter, and carry concise lessons across review iterations through verbal memory.
