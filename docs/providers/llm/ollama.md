# Ollama

The Ollama provider runs models **locally** on your machine — no API key, no
cloud, fully private. Great for offline evaluation and cost-free experimentation.

## When should you use this?

Use it when you want **local, private, free** inference, or to evaluate open-weight
models you already serve with Ollama.

## Prerequisites

- [Ollama](https://ollama.com) installed and running (`ollama serve`).
- A model pulled, e.g. `ollama pull llama3.2`.
- No extra Python package needed (`httpx` is already a dependency).

## Step 1 — Install & start Ollama

```bash
# Install Ollama from https://ollama.com, then:
ollama pull llama3.2
ollama list            # confirm it is available
```

OpenAgent Eval connects to `http://localhost:11434` by default.

## Step 2 — Configure

No API key required:

```yaml title="config.yaml"
llm:
  provider: ollama
  model: llama3.2
  temperature: 0.0
```

When using `config.yaml`, the shared `LLMConfig` default temperature is
`0.0`. You can override it explicitly as shown above.

## Step 3 — Run

```bash
oaeval run config.yaml
```

## Python SDK example

```python title="eval_ollama.py"
import asyncio

from openagent_eval.config.models import Config, LLMConfig
from openagent_eval.core.engine import Engine

config = Config(
    dataset={"path": "data/questions.json"},
    llm=LLMConfig(provider="ollama", model="llama3.2", temperature=0.0),
    retriever={"provider": "mock"},
    metrics={"generation": ["faithfulness", "answer_relevancy"]},
)

engine = Engine(config)
report = asyncio.run(engine.run(dataset))
print(report.summary["metrics_summary"])
```

## All configuration options

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `provider` | `str` | — | Must be `ollama`. |
| `model` | `str` | `llama3.2` | Any pulled Ollama model. |
| `temperature` | `float` | `0.0` via config; `0.7` when instantiated directly | Sampling temperature (0.0–2.0). |
| `max_tokens` | `int \| null` | `null` | Caps completion length. |
| `base_url` | `str` | `http://localhost:11434` | Constructor option; not configurable through `LLMConfig`. |
| `timeout` | `float` | `120.0` | Constructor option; not configurable through `LLMConfig`. |

!!! warning "Temperature defaults depend on how Ollama is created"
    When OpenAgent Eval creates Ollama from `config.yaml` or an
    `LLMConfig`, the shared `LLMConfig.temperature` default is **`0.0`**.
    When you instantiate `Ollama()` directly without a config, its constructor
    default is **`0.7`**. Set the temperature explicitly when you need a
    particular sampling setting.

!!! warning "Custom server URL and timeout require direct instantiation"
    `base_url` and `timeout` are not fields on `LLMConfig`, so they cannot
    be set through the normal provider factory/configuration path. To use a
    different host or timeout, instantiate the provider directly:

    ```python
    from openagent_eval.providers.llm.ollama import Ollama

    llm = Ollama(
        model="llama3.2",
        base_url="http://192.168.1.10:11434",
        timeout=180.0,
    )
    ```

## Using the provider directly

Both `generate_with_usage(...)` and `generate_with_usage_sync(...)` return an
`LLMResponse`, not a `tuple[str, TokenUsage]`. The response contains the
generated `content`, model name, token `usage`, provider name, and request
`latency_ms`.

For example:

```python
response = await llm.generate_with_usage("What is RAG?")
print(response.content)
print(response.usage.total_tokens)
```

## Troubleshooting

- **Connection refused** — make sure `ollama serve` is running and the model is
  pulled (`ollama list`).
- **Unexpected sampling behaviour** — check how the provider was constructed:
  configured runs default to temperature `0.0`, while direct `Ollama()`
  construction defaults to `0.7`.

## Related

- Compare with other LLMs in [index.md](index.md).
- Pair with any retriever from [../retrievers/index.md](../retrievers/index.md).
