---
name: gortex-camel-models-3-dirs
description: "Work in the camel/models +3 dirs area — 33 symbols across 5 files (87% cohesion)"
---

# camel/models +3 dirs

33 symbols | 5 files | 87% cohesion

## When to Use

Use this skill when working on files in:
- `camel-quarkus-datagrid-tester/src/main/java/io/jeannyil/beans/ServiceResponseHelper.java`
- `camel-quarkus-datagrid-tester/src/main/java/io/jeannyil/models/ResponseMessage.java`
- `camel-quarkus-rhoam-webhook-handler-api/src/main/java/io/jeannyil/quarkus/camel/beans/ResponseMessageHelper.java`
- `camel-quarkus-rhoam-webhook-handler-api/src/main/java/io/jeannyil/quarkus/camel/models/ErrorMessageType.java`
- `camel-quarkus-rhoam-webhook-handler-api/src/main/java/io/jeannyil/quarkus/camel/models/ResponseMessage.java`

## Key Files

| File | Symbols |
|------|---------|
| `camel-quarkus-datagrid-tester/src/main/java/io/jeannyil/beans/ServiceResponseHelper.java` | fileName, content, ServiceResponseHelper, generateResponseMessage |
| `camel-quarkus-datagrid-tester/src/main/java/io/jeannyil/models/ResponseMessage.java` | getFileName, content, toString, fileName, getContent, ... |
| `camel-quarkus-rhoam-webhook-handler-api/src/main/java/io/jeannyil/quarkus/camel/beans/ResponseMessageHelper.java` | ResponseMessageHelper, errorCode, generateOKResponseMessage, generateKOResponseMessage, errorDescription, ... |
| `camel-quarkus-rhoam-webhook-handler-api/src/main/java/io/jeannyil/quarkus/camel/models/ErrorMessageType.java` | code, ErrorMessageType, setDescription, message, setMessage, ... |
| `camel-quarkus-rhoam-webhook-handler-api/src/main/java/io/jeannyil/quarkus/camel/models/ResponseMessage.java` | setStatus, status, error, setError |

## Entry Points

- `camel-quarkus-rhoam-webhook-handler-api/src/main/java/io/jeannyil/quarkus/camel/beans/ResponseMessageHelper.java::ResponseMessageHelper.generateKOResponseMessage`
- `camel-quarkus-datagrid-tester/src/main/java/io/jeannyil/beans/ServiceResponseHelper.java::ServiceResponseHelper.generateResponseMessage`
- `camel-quarkus-rhoam-webhook-handler-api/src/main/java/io/jeannyil/quarkus/camel/beans/ResponseMessageHelper.java::ResponseMessageHelper.generateOKResponseMessage`

## How to Explore

```
analyze(operation:"communities", id:"community-13")
explore(operation:"context", task:"understand camel/models +3 dirs", format:"gcx")
relations(operation:"usages", target:{symbol:"camel-quarkus-rhoam-webhook-handler-api/src/main/java/io/jeannyil/quarkus/camel/beans/ResponseMessageHelper.java::ResponseMessageHelper.generateKOResponseMessage"}, format:"gcx")
```

_`format: "gcx"` returns the [GCX1 compact wire format](../../docs/wire-format.md) — round-trippable, ~27% fewer tokens than JSON. Drop it for JSON output; agents using `@gortex/wire` or the Go `github.com/gortexhq/gcx-go` package decode either._
