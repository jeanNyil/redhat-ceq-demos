---
name: gortex-jsonvalidation-models-2-dirs-error
description: "Work in the jsonvalidation/models +2 dirs · Error area — 36 symbols across 4 files (93% cohesion)"
---

# jsonvalidation/models +2 dirs · Error

36 symbols | 4 files | 93% cohesion

## When to Use

Use this skill when working on files in:
- `camel-quarkus-jsonvalidation-api/src/main/java/io/github/jeannyil/quarkus/camel/jsonvalidation/beans/ErrorResponseHelper.java`
- `camel-quarkus-jsonvalidation-api/src/main/java/io/github/jeannyil/quarkus/camel/jsonvalidation/models/Error.java`
- `camel-quarkus-jsonvalidation-api/src/main/java/io/github/jeannyil/quarkus/camel/jsonvalidation/models/ErrorResponse.java`
- `camel-quarkus-xmlvalidation-api/src/main/java/io/jeannyil/quarkus/camel/xmlvalidation/beans/ErrorResponseHelper.java`

## Key Files

| File | Symbols |
|------|---------|
| `camel-quarkus-jsonvalidation-api/src/main/java/io/github/jeannyil/quarkus/camel/jsonvalidation/beans/ErrorResponseHelper.java` | message, id, description, ErrorResponseHelper, generateErrorResponse |
| `camel-quarkus-jsonvalidation-api/src/main/java/io/github/jeannyil/quarkus/camel/jsonvalidation/models/Error.java` | description, getMessages, Error.<init>, description, id, ... |
| `camel-quarkus-jsonvalidation-api/src/main/java/io/github/jeannyil/quarkus/camel/jsonvalidation/models/ErrorResponse.java` | error, getError, ErrorResponse.<init>, ErrorResponse.<init>, ErrorResponse, ... |
| `camel-quarkus-xmlvalidation-api/src/main/java/io/jeannyil/quarkus/camel/xmlvalidation/beans/ErrorResponseHelper.java` | message, id, ErrorResponseHelper, description, generateErrorResponse |

## Entry Points

- `camel-quarkus-jsonvalidation-api/src/main/java/io/github/jeannyil/quarkus/camel/jsonvalidation/beans/ErrorResponseHelper.java::ErrorResponseHelper.generateErrorResponse`
- `camel-quarkus-xmlvalidation-api/src/main/java/io/jeannyil/quarkus/camel/xmlvalidation/beans/ErrorResponseHelper.java::ErrorResponseHelper.generateErrorResponse`

## How to Explore

```
analyze(operation:"communities", id:"community-10")
explore(operation:"context", task:"understand jsonvalidation/models +2 dirs · Error", format:"gcx")
relations(operation:"usages", target:{symbol:"camel-quarkus-jsonvalidation-api/src/main/java/io/github/jeannyil/quarkus/camel/jsonvalidation/beans/ErrorResponseHelper.java::ErrorResponseHelper.generateErrorResponse"}, format:"gcx")
```

_`format: "gcx"` returns the [GCX1 compact wire format](../../docs/wire-format.md) — round-trippable, ~27% fewer tokens than JSON. Drop it for JSON output; agents using `@gortex/wire` or the Go `github.com/gortexhq/gcx-go` package decode either._
