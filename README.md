# AI Workflow Resilience Demo

A demonstration of retries, exponential backoff, circuit breakers, and graceful degradation for AI workflows.

## Features

- Configurable retry and backoff logic
- Circuit breaker implementation for flaky downstream services
- Timeouts for external calls
- Fallback responses (cached or simplified results)
- Simple HTTP API to trigger workflows and simulate failures

## Tech Stack

- Python, FastAPI
- httpx
- Redis (optional for stateful breakers)

## Getting Started

```bash
pip install -r requirements.txt
uvicorn src.services.api:app --reload
```

## Demo Scenario
- Enable the flaky external service.
- Trigger workflows and show retries + backoff.
- Increase failure rate to trip the circuit breaker.
- Show fallback responses and later automatic recovery.




### 📁 Structure
ai-workflow-resilience-demo/
├─ src/
│  ├─ external/
│  │  └─ flaky_service.py
│  ├─ reliability/
│  │  ├─ retry.py
│  │  ├─ backoff.py
│  │  ├─ circuit_breaker.py
│  │  └─ fallback.py
│  ├─ services/
│  │  └─ api.py
│  └─ config/
│     └─ settings.py
├─ tests/
│  ├─ test_circuit_breaker.py
│  └─ test_retries.py
├─ docs/
│  ├─ architecture.md
│  └─ failure-scenarios.md
├─ README.md
└─ requirements.txt

Design Notes
See docs/failure-scenarios.md for example chaos experiments.
