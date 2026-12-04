---
name: gortex-jeannyil-models-2-dirs
description: "Work in the jeannyil/models +2 dirs area — 21 symbols across 4 files (61% cohesion)"
---

# jeannyil/models +2 dirs

21 symbols | 4 files | 61% cohesion

## When to Use

Use this skill when working on files in:
- `camel-quarkus-datagrid-tester/src/main/java/io/jeannyil/beans/ServiceResponseHelper.java`
- `camel-quarkus-datagrid-tester/src/main/java/io/jeannyil/models/ErrorMessage.java`
- `camel-quarkus-datagrid-tester/src/main/java/io/jeannyil/models/ResponseMessage.java`
- `camel-quarkus-rhoam-webhook-handler-api/src/main/java/io/jeannyil/quarkus/camel/models/ResponseMessage.java`

## Key Files

| File | Symbols |
|------|---------|
| `camel-quarkus-datagrid-tester/src/main/java/io/jeannyil/beans/ServiceResponseHelper.java` | errorDescription, errorCode, errorMessage, generateErrorMessage |
| `camel-quarkus-datagrid-tester/src/main/java/io/jeannyil/models/ErrorMessage.java` | toString, getMessage, description, message, description, ... |
| `camel-quarkus-datagrid-tester/src/main/java/io/jeannyil/models/ResponseMessage.java` | fileName, ResponseMessage.<init>, content |
| `camel-quarkus-rhoam-webhook-handler-api/src/main/java/io/jeannyil/quarkus/camel/models/ResponseMessage.java` | JsonCreator |

## How to Explore

```
analyze(operation:"communities", id:"community-2")
explore(operation:"context", task:"understand jeannyil/models +2 dirs", format:"gcx")
```

_`format: "gcx"` returns the [GCX1 compact wire format](../../docs/wire-format.md) — round-trippable, ~27% fewer tokens than JSON. Drop it for JSON output; agents using `@gortex/wire` or the Go `github.com/gortexhq/gcx-go` package decode either._
