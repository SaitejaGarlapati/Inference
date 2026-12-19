# Architecture

A local inference gateway that sits between AI coding tools and the models they use. Tools connect to one address and ask for a kind of job. The gateway picks the model, adds the provider credentials, and handles retries and failover.

It is built on [agentgateway](https://agentgateway.dev/), an open source proxy for LLM, MCP and agent traffic.

```mermaid
flowchart TB
    crush["crush<br/>own virtual key"]
    omp["omp<br/>own virtual key"]

    subgraph gateway["agentgateway on 127.0.0.1:4000"]
        direction LR
        auth["1. Check<br/>virtual key"] --> route["2. Pick model<br/>by rules"]
        route --> creds["3. Swap in<br/>provider key"]
        creds --> send["4. Send, retry,<br/>fail over"]
    end

    main["main<br/>3rd-party model for text"]
    vision["vision<br/>3rd-party model that reads images"]
    quick["quick<br/>3rd-party model, reasoning off"]

    crush -- "smart, fast" --> gateway
    omp -- "smart, fast" --> gateway
    gateway --> main
    gateway --> vision
    gateway --> quick
```

## Components

| Component | Role |
| --- | --- |
| Gateway | Listens on one port for OpenAI-style chat requests |
| Virtual keys | Identify each tool and limit which names it can call. The gateway replaces them with the provider key, so tools never hold it |
| Models (`main`, `vision`, `quick`) | The real upstreams: address, model name, credentials and health rules. Not callable by tools directly |
| Virtual models (`smart`, `fast`) | The names tools use. Each one holds the rules for choosing a model |
| Logs, metrics and UI | Show the tool, model, token counts, status and duration of each request |

`main`, `vision` and `quick` are roles, not fixed models. Two roles can point to the same model with different settings. The model behind each one is set by an environment variable, so it can change without touching the tools or the routing rules.

## Model selection

### `smart`

The default for interactive work. Rules are checked in order:

| Request | Answered by | If that model is down |
| --- | --- | --- |
| The chat contains an image | `vision` | The request fails, because `main` can't read images |
| Anything else | `main` | `vision` |

The rules look at the whole chat, not just the latest message. Tools resend the full history every time, so the choice stays the same as a chat grows. Adding an image partway through moves the chat to `vision` once, and it stays there.

### `fast`

For small background jobs such as chat titles and summaries. It uses `quick` first and `vision` as the backup. crush and omp can both send these jobs to a separate model from the main conversation.

`quick` turns reasoning off with `reasoning_effort: none`. With reasoning on, a title request can spend its whole token limit thinking and return no text. Not every model honours this setting, so `quick` needs one that does.

The backup doesn't share that setting. While `quick` is down, titles may be empty or cut off, but the job still gets an answer. To keep that window short, `quick` rests for 30 seconds instead of 10 minutes: these are one-off requests with no KV cache to protect.

### `smart-text`

A helper that gives `smart` its failover order. It isn't in any key's `allowedModels`, so a tool that calls it directly gets a 403. `smart` can still route to it, because only the requested name is checked.

## Failover

Failover combines two settings:

- **Eviction** takes a model out of rotation after two failures in a row, for 10 minutes (30 seconds for `quick`).
- **Retry** sends a failed request again, up to two more times.

Both are needed. Eviction only affects requests that arrive afterwards, so without a retry the request that found the failure would still return an error.

```mermaid
sequenceDiagram
    participant T as Tool
    participant G as Gateway
    participant M as main
    participant V as vision
    T->>G: chat request for smart
    G->>M: attempt 1
    M-->>G: 503
    G->>M: attempt 2
    M-->>G: 503
    Note over G: main evicted for 10 minutes
    G->>V: attempt 3
    V-->>G: 200
    G-->>T: answer
```

A single failure is retried on the same model and does not cause a switch. Retries apply to status codes 500, 502, 503 and 504.

**Rate limits (429) are not retried.** agentgateway's retries use a fixed delay and can't honour `Retry-After`, so 429 is left out of the retry list. The response goes straight back to the tool with the header intact, and it doesn't cause a switch.

**Streaming:**

- A failure before the first token is retried as usual, and the tool only sees the successful answer.
- A failure partway through an answer can't be retried, because the tool already has part of it. The stream ends early, and this doesn't count towards eviction.
- Eviction only affects new requests. Answers already streaming from that model finish normally.

## KV cache

A KV cache only works with the model that built it. When a chat moves to a different model, the history is safe but the new model has to process all of it again before it can answer.

Measured on two 3rd-party models with chats of 25,000 to 37,000 tokens, time to first token was about 9 to 12 seconds without a cache and under 1 second with one.

The design keeps each chat on one model wherever it can:

- **Two failures before switching**, so a brief error doesn't throw the cache away.
- **A 10-minute rest**, so a chat doesn't bounce back and pay the cost twice. Eviction applies to every chat using that model, not just one.
- **Rules that depend on the whole chat**, so the same chat keeps getting the same answer.
- **No weighted routing between different models**, because the split is decided per request and would move chats at random.

## Configuration

```yaml
config:
  adminAddr: 127.0.0.1:15000      # UI
  statsAddr: 127.0.0.1:15020      # metrics
  readinessAddr: 127.0.0.1:15021

gateways:
  default:
    port: 4000
    bindAddress: 127.0.0.1

llm:
  policies:
    apiKey:
      mode: strict                # no valid key, no access
      keys:
      - key: "$CRUSH_KEY"
        metadata: { user: crush }
        allowedModels: [smart, fast]
      - key: "$OMP_KEY"
        metadata: { user: omp }
        allowedModels: [smart, fast]
    retry:
      attempts: 2
      backoff: 200ms
      codes: [500, 502, 503, 504] # not 429, see Failover

  models:
  - name: main                    # default for text
    visibility: internal          # tools can't call it directly
    provider:
      custom:
        formats: [{ type: completions }]
    params:
      baseUrl: "$THIRD_PARTY_URL"
      model: "$MAIN_MODEL"
      apiKey: { file: ./secrets/third-party.key }
    health:
      eviction: { consecutiveFailures: 2, duration: 10m }
  - name: vision                  # can read images
    visibility: internal
    provider:
      custom:
        formats: [{ type: completions }]
    params:
      baseUrl: "$THIRD_PARTY_URL"
      model: "$VISION_MODEL"
      apiKey: { file: ./secrets/third-party.key }
    health:
      eviction: { consecutiveFailures: 2, duration: 10m }
  - name: quick                   # titles and summaries
    visibility: internal
    provider:
      custom:
        formats: [{ type: completions }]
    params:
      baseUrl: "$THIRD_PARTY_URL"
      model: "$QUICK_MODEL"
      apiKey: { file: ./secrets/third-party.key }
    overrides:
      reasoning_effort: none
    health:
      eviction: { consecutiveFailures: 2, duration: 30s } # no cache to protect

  virtualModels:
  - name: smart
    routing:
      conditional:
        targets:
        - model: vision
          when: >-
            llmRequest.messages.exists(m, type(m.content) == list &&
            m.content.exists(p, p.type == "image_url"))
        - model: smart-text       # everything else
  - name: smart-text
    routing:
      failover:
        targets:
        - { model: main, priority: 0 }
        - { model: vision, priority: 1 }
  - name: fast
    routing:
      failover:
        targets:
        - { model: quick, priority: 0 }
        - { model: vision, priority: 1 }
```

| Setting | Purpose |
| --- | --- |
| `THIRD_PARTY_URL` | Base URL of the OpenAI-compatible API |
| `MAIN_MODEL`, `VISION_MODEL`, `QUICK_MODEL` | Provider model names for the three roles |
| `CRUSH_KEY`, `OMP_KEY` | Virtual keys, one per tool |
| `secrets/third-party.key` | File holding the provider key |

This configuration is written for agentgateway 1.8.1.

## Security

- **Local only.** agentgateway listens on every network interface by default, including its metrics and readiness ports. Every address is set to `127.0.0.1` to prevent that.
- **Keys are separated.** Tools only hold virtual keys, and the provider only ever sees its own key. One tool can be cut off without changing the provider key, and each key can only call `smart` and `fast`.
- **Nothing private in git.** The provider address, model names and keys live in `.env` and `secrets/`, which are ignored.
- **Logs are private.** Responses and access logs contain the provider's real model names.
- **Prompts leave the machine.** Requests to 3rd-party models may be recorded by the provider.

## Adding a model

Any server with an OpenAI-compatible API can be added under `models`, including one running locally. To use it, add it to the targets of a virtual model, or give it a virtual model of its own.

A virtual model with a single target has no failover. That suits a local model used for private prompts: if it is down, the request fails instead of going to a 3rd party.
