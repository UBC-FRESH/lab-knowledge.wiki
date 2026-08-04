# Agent-Assisted Modelling in the FRESH System

## What this is

The FRESH Lab modelling system — **ws3**, **femic**, **fhops**, **freshforge**, **nemora**, **freshfibre**, and related packages — is powerful but notoriously steep to learn and easy to use incorrectly. A Woodstock model file that is off by one column, has a wrong transition code, or uses the wrong area designation will silently produce wrong numbers or crash in opaque ways.

**Embedded agent capabilities** are the answer built into the software itself. Instead of an agent outside the package guessing at the API, the package exposes operations where *the package validates the model's output before returning it*. The software helps you get past the hump.

This serves two kinds of users equally:

- **Human researchers** — stuck on a confusing import error or mask expression, you get a specific diagnosis and a verified fix, not a generic error message.
- **LLM agents** (coding assistants, deputy developers) — working on your code, the package gives the agent a real oracle to query rather than leaving it to hallucinate plausible-but-wrong API calls.

## The core design principle: no oracle, no capability

Every capability has three parts:

1. A **prompt** owned by the package — not a general-purpose chat
2. A **validator** that checks the model's output against real package state — re-parsing the file, resolving the mask, confirming the symbol exists
3. A **bounded retry loop** — failed validation feeds the reason back into the next prompt attempt

Output that fails validation **never reaches the caller**. The capability either returns a validated result or `ok=False` with the specific reasons. It never returns a best guess.

This is not a chatbot with a memory. It is a structured oracle with a cheap, real check.

## Which packages support this

| Package | Status | Capabilities |
|---|---|---|
| **ws3** | Implemented (2026-08) | `build_mask`, `explain_exception`, `diagnose_import` |
| **femic** | Coming soon | TBD |
| **fhops** | Coming soon | TBD |
| **freshforge** | Coming soon | TBD |
| **nemora** | Planned | TBD |
| **freshfibre** | Planned | TBD |

The capability framework lives in **`fresh-agent-core`** (shared, independently versioned). Each package adopts the framework and contributes only its own capabilities and validators.

## Quick start

### 1. Install

```bash
pip install ws3[agent]        # capabilities only
pip install ws3[agent-mcp]    # capabilities + MCP server for agent-workbench
```

`import ws3` never loads the agent layer — it is fully optional and adds no network I/O at import time.

### 2. Point at a model endpoint

Any OpenAI-compatible `/chat/completions` endpoint works. The system has been tested with:

- MiniMax-M2.7 class models (no extra headers needed)
- Self-hosted Ornith variants (35B FP8, 9B GGUF) behind CloudFlare Access (requires two SSO headers)

Configuration via environment:

```bash
export FRESH_AGENT_ENDPOINT="https://your-endpoint/v1"
export FRESH_AGENT_MODEL="your-model-id"
export FRESH_AGENT_API_KEY="..."          # optional; "foo" works for open endpoints
export FRESH_AGENT_HEADERS='{"CF-Access-Client-Id": "<id>.access", "CF-Access-Client-Secret": "<secret>"}'
```

Or programmatically:

```python
from fresh_agent_core.config import AgentConfig
config = AgentConfig(
    endpoint="https://your-endpoint/v1",
    model="your-model-id",
    api_key="foo",
    # headers={"CF-Access-Client-Id": "...", "CF-Access-Client-Secret": "..."},
)
```

### 3. Use a capability

```python
import ws3.agent
from ws3.agent.capabilities.diagnose_import import ImportFailure

# A real import failure from your model
failure = ImportFailure(
    model_path="/path/to/your/model",
    model_name="my_model",
    section="AREAS",
    error="FileNotFoundError: my_model.are not found",
    excerpt="*A 29 managed 2901000 sbps_pli 2921000 16 5.875493",
)

result = ws3.agent.run('diagnose_import', failure, config=config)
print("OK:", result.ok)
if result.ok:
    print("Diagnosis:", result.value)
else:
    for reason in result.errors:
        print("Rejected:", reason)
```

## The three ws3 capabilities

### `diagnose_import` — "why won't my model file import?"

**Validator:** Applies the suggested fix to a scratch copy and genuinely re-imports the section.

When a Woodstock model file fails to import, `diagnose_import` takes the failing section and error, asks the model to diagnose the cause and propose a corrected line, then verifies the fix by re-importing with the correction applied.

Common diagnoses include wrong section header (`*A` vs `*AREA`), off-by-one column counts, incorrect transition codes, and malformed yield table references.

### `build_mask` — "what is the right mask expression for my stands?"

**Validator:** Resolves the proposed mask against the actual `ForestModel` to at least one development type.

Mask expressions select development types by theme and layer. They are easy to get wrong in ways that silently select zero stands or the wrong ones. `build_mask` takes a plain-language description ("mature spruce leading stands on medium sites") and returns a mask that is guaranteed to match at least one actual development type in your model.

### `explain_exception` — "what does this error mean and what do I do?"

**Validator:** Every `ws3` symbol, attribute, and module path the explanation cites must actually exist in the installed package.

When an exception crashes a model run or import, `explain_exception` takes the traceback and context, explains the cause in plain language, and proposes next steps. The validator checks that all module references (`ws3.forest`, `ws3.common`, etc.) are real before returning — it will not let a hallucinated API escape.

## Common setup issues

**`available()` returns `False`**

The agent layer is not configured. Either pass an explicit `AgentConfig`, set the environment variables, or create `~/.config/fresh-agent/config.toml`. Run `python3 -c "import ws3.agent; print(ws3.agent.core_installed())"` to distinguish "not installed" from "installed but not configured".

**`ProviderError: content is NoneType`**

Your model endpoint is routing its response through the `reasoning` field instead of `content`. This typically happens when `temperature=0` is explicitly set. Use the model defaults (do not set `temperature` at all). The `fresh_agent_core` provider handles this automatically; if you are using a raw client, patch its content extraction to fall back to `message.get('reasoning')`.

**Everything returns `ok=False` with validation failures**

This is the system working correctly — the model is producing output that fails the real oracle check. Look at `result.errors` for the specific reasons. If all attempts fail with similar errors, the model may not have enough context in the prompt; check that the `context` argument is a fully loaded `ForestModel`.

## How to add a capability

**Rule one: no oracle, no capability. Write the validator first.**

A capability without a real validator is a chatbot with extra steps, and it will quietly produce confident wrong answers. The validator must touch genuine package state.

The pattern:

1. Write the validator — a function that returns `Verdict.valid()` or `Verdict.invalid('specific reason')`
2. Write the prompt that asks the model to produce the output
3. Write the parse function that extracts a candidate from the raw completion, raising `ParseError` if it is unusable
4. Wire it into the retry loop with `max_attempts=3`

Test with bad output, not just good. The key assertion is *invalid output never escapes the loop*. Use `fresh_agent_core.FakeProvider` to inject malformed responses:

```python
from fresh_agent_core import FakeProvider
provider = FakeProvider([
    'not json at all',                      # malformed
    '{"mask": "? ? nonexistent"}',          # well-formed, fails validation
    '{"mask": "? ? ? ?"}',                  # finally valid
])
```

## Contributing new capabilities

If you are adding capabilities to a FRESH Lab package:

1. The capability and its validator live in the package (e.g. `ws3/agent/capabilities/`)
2. The shared runtime (`fresh-agent-core`) is a dependency, not a home for package-specific logic
3. Validator must be genuinely cheap to run — no external calls, no expensive computation
4. Every new capability needs a provenance record; the framework handles this automatically
5. Document the validator's oracle in the capability `description` field so a caller knows what guarantee they are getting

See the [ws3 agent-capabilities documentation](https://github.com/UBC-FRESH/ws3/blob/main/docs/source/guides/agent-capabilities.rst) for the full contract and code examples.

## Further reading

- [ws3 Agent Capabilities guide](https://github.com/UBC-FRESH/ws3/blob/main/docs/source/guides/agent-capabilities.rst) — full technical reference
- [ws3 parallel model building](ws3-Parallel-Model-Building-&-HiGHS-Solver-—-How‐To-and-Tuning) — using ws3's HiGHS solver integration
- [fresh-agent-core on GitHub](https://github.com/UBC-FRESH/fresh-agent-core) — shared runtime
