---
name: gortex-camel-constants
description: "Work in the camel/constants area — 4 symbols across 1 files (100% cohesion)"
---

# camel/constants

4 symbols | 1 files | 100% cohesion

## When to Use

Use this skill when working on files in:
- `camel-quarkus-rhoam-webhook-handler-api/src/main/java/io/jeannyil/quarkus/camel/constants/DirectEndpointConstants.java`

## Key Files

| File | Symbols |
|------|---------|
| `camel-quarkus-rhoam-webhook-handler-api/src/main/java/io/jeannyil/quarkus/camel/constants/DirectEndpointConstants.java` | DirectEndpointConstants, DIRECT_PING_WEBHOOK, DIRECT_SEND_TO_AMQP_QUEUE, DIRECT_GENERATE_ERROR_MESSAGE |

## How to Explore

```
analyze(operation:"communities", id:"community-14")
explore(operation:"context", task:"understand camel/constants", format:"gcx")
```

_`format: "gcx"` returns the [GCX1 compact wire format](../../docs/wire-format.md) — round-trippable, ~27% fewer tokens than JSON. Drop it for JSON output; agents using `@gortex/wire` or the Go `github.com/gortexhq/gcx-go` package decode either._
