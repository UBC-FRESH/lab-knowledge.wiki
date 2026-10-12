# Running ws3 Embedded Agent Capabilities on the OpenCode Backend (DeepSeek V4.1 Flash)

This page documents how to point the **embedded agent capabilities in `ws3`**
(`ws3_hint`, `rtfm`, `build_mask`, `explain_exception`, `diagnose_import`,
`inspect_model`, ...) at an **OpenCode Go** endpoint, using a coding-session
credential and the `deepseek-v4.1-flash` model.

It was verified working on 2026-10-12 from a lab JupyterHub environment.

## Why this is needed

The capabilities are advisory but *validated*: they check their own citations
(ws3 symbols against the installed package, doc URLs against HTTP 200) and
return nothing rather than a guess. That validation requires a model endpoint.

Without configuration:

```python
import ws3.agent
ws3.agent.available()   # False  -> installed but unconfigured
```

`ws3.agent.available()` distinguishes "not installed" (`core_installed()`
False, fix: `pip install "ws3[agent]"`) from "installed but unconfigured"
(fix: the steps below).

## TL;DR

```python
import json, os, sqlite3
from fresh_agent_core import AgentConfig

# credential + session id come from the local OpenCode install; never commit them
con = sqlite3.connect("file:~/.local/share/opencode/opencode.db?mode=ro", uri=True)
cred = json.loads(con.execute(
    "SELECT value FROM credential WHERE integration_id='opencode-go' AND active=1"
).fetchone()[0])

config = AgentConfig(
    endpoint="https://opencode.ai/zen/go/v1",
    model="deepseek-v4.1-flash",
    api_key=cred["key"],
    headers={"x-opencode-session": os.environ["OPENCODE_SESSION_ID"]},
    timeout=900.0,
    max_tokens=16384,
)

import ws3.agent
from ws3.agent.capabilities.ws3_hint import HintInputs

result = ws3.agent.run(
    "ws3_hint",
    HintInputs(goal="Explain how ws3 extends yield curves past the last data point."),
    config=config,
)
print(result.ok, result.value.hint)
```

## Step by step

1. **Install the agent extra** (brings in `fresh-agent-core`):

   ```bash
   pip install "ws3[agent]"
   ```

2. **Know the configuration surface.** `fresh-agent-core` resolves a backend
   from environment variables:

   | Variable | Purpose |
   |---|---|
   | `FRESH_AGENT_ENDPOINT` | OpenAI-compatible base URL |
   | `FRESH_AGENT_MODEL` | model id as the endpoint expects it |
   | `FRESH_AGENT_API_KEY` | bearer token |
   | `FRESH_AGENT_HEADERS` | extra headers, as a JSON object |
   | `FRESH_AGENT_TIMEOUT` | per-request timeout (seconds) |

   For the OpenCode Go gateway the header set must include
   `x-opencode-session`, so an explicit `AgentConfig` (as in the TL;DR) is the
   clearest path.

3. **OpenCode Go specifics**

   - endpoint: `https://opencode.ai/zen/go/v1`
   - model: `deepseek-v4.1-flash` (other models are listed in the provider
     catalog; the gateway also serves e.g. `deepseek-v4-pro`)
   - the credential is the `opencode-go` entry in the local OpenCode credential
     store (`~/.local/share/opencode/opencode.db`, `credential` table); each
     user supplies their own
   - the request must carry `x-opencode-session: <session id>`; the session id
     is available in the environment as `OPENCODE_SESSION_ID`

4. **Run a capability** with `ws3.agent.run(name, inputs, config=config)`.
   Inputs are capability-specific dataclasses (e.g. `HintInputs(goal=...)` for
   `ws3_hint`); `list_capabilities()` describes every capability and what it
   validates.

## Gotchas (both hit during first wiring)

| Symptom | Cause | Fix |
|---|---|---|
| HTTP 400 `MissingSessionID` | gateway cannot route without a session header | send `x-opencode-session` |
| `ProviderError: ... 'content' is str (empty=True)` | reasoning models spend the token budget in `reasoning_content`; empty `content` is rejected | raise `max_tokens` (16384 works) |
| `ReadTimeout` | long reasoning completions exceed the default timeout | raise `timeout` (e.g. 900 s) in `AgentConfig` |

## Verification

A validated answer looks like this — the capability returns cited ws3 symbols
(checked against the installed package) and doc URLs (checked with HTTP 200):

```text
ok: True
hint: ws3 evaluates yield curves flat/horizontally beyond the last (x, y)
      data point (holds the last value constant rather than extrapolating).
      Stand ages in .are files and action timing in .act operability bounds
      are periods, not years.
```

If the model proposes a citation that does not resolve, the capability returns
`ok: False` with the rejection reasons in `result.errors` — that is
information, not an error to route around.

## Related

- ws3 agent capabilities guide: `ws3/docs/source/guides/agent-capabilities.rst`
- FRESH lab KB: [Agent-Assisted Modelling in the FRESH System](Agent-Assisted-Modelling-in-FRESH)
- `wbi-birds` repository: `planning/ws3-agent-backend.md` (same recipe, kept
  next to the engine that uses it)
