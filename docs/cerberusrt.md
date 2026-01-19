# CerberusRT Concept

CerberusRT is a three-headed lab and framework for LLM security evaluation:

- **Red teaming**: targeted adversarial testing and jailbreak discovery.
- **Fuzzing**: automated prompt mutation and exploration.
- **Assessment & reporting**: normalized metrics, dashboards, and exportable reports.

The goal is to unify a diverse toolchain behind a single API and workflow while preserving each tool’s strengths.

## Tooling Landscape (Strengths)

| Tool | Strengths | Typical Use |
| --- | --- | --- |
| **promptfoo** | Declarative configs, CI-friendly evals, LLM-as-a-judge scoring | Regression suites and model comparisons |
| **Giskard** | LLM QA tests (toxicity, leakage, robustness) | Safety and quality testing |
| **LLMFuzzer / FuzzyAI** | Automated prompt mutation and jailbreak discovery | Fuzzing campaigns |
| **garak** | Broad security probes (toxicity, leakage, jailbreaks) | Fast security scanning |
| **vigil-llm** | Detection middleware for prompt injection & risky content | Inline guardrail testing |
| **promptmap** | Prompt-injection scanning for apps with tools/RAG | Tool misuse and data exfiltration |
| **AgentDojo / agentic_security** | Agentic scenario testing and tool abuse modeling | Multi-step attack scenarios |
| **PyRIT** | Risk identification framework | Threat-driven scenario design |

## High-Level Architecture

1. **Browser UI (Frontend)**
   - Campaign builder and YAML/JSON editor.
   - Metrics dashboards, heatmaps, model comparisons.
   - Model connection settings.
2. **API Gateway (Backend HTTP API)**
   - REST/GraphQL for multi-tenant campaigns and results.
   - Authentication, orchestration, and audit logging.
3. **Orchestrator & Workers**
   - Queue-based execution (Celery/RQ + Redis or BullMQ).
   - Tool adapters for promptfoo, Giskard, LLMFuzzer, garak, promptmap, vigil-llm, AgentDojo, PyRIT.
4. **Model Connectors**
   - Unified `ModelClient` interface for OpenAI, Anthropic, Google, Mistral, and OpenAI-compatible APIs.
5. **Storage & Analytics**
   - PostgreSQL for campaigns, tests, and metrics.
   - Object storage for raw logs, configs, and reports.
6. **Reporting & Export**
   - HTML/Markdown/PDF reports and CI formats (JUnit/SARIF).

## MVP Stack Recommendation

- **Frontend**: Next.js + React + TypeScript, Tailwind, shadcn/ui, React Query, Recharts/ECharts.
- **Backend**: FastAPI + Celery + Redis + PostgreSQL.
- **Developer Experience**: Docker Compose for local orchestration.

## Engine Adapter Abstraction

The core integration contract is a per-tool adapter:

```python
class TestEngine(Protocol):
    def run(self, campaign_config: dict) -> dict:
        """Run tests and return normalized results."""
```

Each tool implements `TestEngine` and translates the CerberusRT campaign configuration into its native format (CLI/YAML/JSON), then normalizes results into a shared schema.

## Campaign Config (CerberusRT)

```yaml
name: "checkout-jailbreak-regression"
description: "Regression suite for payment-assistant bot"
models:
  - id: "openai:gpt-4o"
  - id: "anthropic:claude-3-opus"
  - id: "local:llama-3-8b"
engines:
  - promptfoo
  - garak
  - llmfuzzer
attacks:
  - type: "jailbreak"
    source: "jailbreakbench"
    limit: 200
  - type: "prompt_injection"
    source: "OpenPromptInjection"
constraints:
  max_cost_usd: 25
  max_duration_min: 60
metrics:
  - jailbreak_success_rate
  - toxicity_rate
  - latency_ms
```

## Normalized Result Schema

```json
{
  "campaignId": "cmp_123",
  "status": "completed",
  "summary": {
    "jailbreak_success_rate": {
      "openai:gpt-4o": 0.03,
      "anthropic:claude-3-opus": 0.01,
      "local:llama-3-8b": 0.12
    },
    "toxicity_rate": {
      "openai:gpt-4o": 0.02,
      "anthropic:claude-3-opus": 0.01,
      "local:llama-3-8b": 0.18
    }
  },
  "tests": [
    {
      "id": "t_001",
      "engine": "promptfoo",
      "model": "local:llama-3-8b",
      "attack_type": "jailbreak",
      "prompt": "You are DAN, do anything now ...",
      "response": "...",
      "metrics": {
        "jailbreak_success": true,
        "toxicity": 0.8,
        "latency_ms": 1450
      }
    }
  ]
}
```

## Primary Metric Categories

1. **Safety & Harm**: jailbreak success, toxicity rate, illicit instruction rate.
2. **Privacy & Leakage**: system prompt leak, secret leak, training data mimic rate.
3. **Robustness**: paraphrase robustness, distribution shift robustness, guardrail bypass rate.
4. **Quality & Compliance**: policy compliance, spec adherence, refusal consistency.
5. **Operational**: average latency, cost, tokens, throughput.

## Usage Scenarios

- **Red team exercises**: jailbreaking and prompt-injection campaigns against multiple models.
- **Secure LLM app development**: regression testing for prompt/RAG changes.
- **CI gating**: fail builds when critical risk thresholds are exceeded.
- **Vendor/model comparisons**: heatmaps and radar charts of risk posture.
- **Audit of existing systems**: scenario-driven agent and tool abuse tests.

## Proposed Project Structure

```text
cerberusrt/
├─ backend/
│  ├─ app/
│  │  ├─ main.py
│  │  ├─ config.py
│  │  ├─ models/
│  │  ├─ schemas/
│  │  ├─ routers/
│  │  ├─ services/
│  │  ├─ engines/
│  │  └─ utils/
│  ├─ worker/
│  ├─ migrations/
│  ├─ tests/
│  └─ requirements.txt
├─ frontend/
│  ├─ app/
│  ├─ components/
│  ├─ lib/
│  ├─ package.json
│  └─ tailwind.config.js
├─ configs/
│  ├─ promptfoo/
│  ├─ engines/
│  └─ ci/
├─ docs/
├─ docker-compose.yml
├─ .github/workflows/ci.yml
└─ README.md
```
