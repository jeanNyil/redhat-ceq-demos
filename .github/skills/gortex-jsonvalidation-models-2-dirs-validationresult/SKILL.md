---
name: gortex-jsonvalidation-models-2-dirs-validationresult
description: "Work in the jsonvalidation/models +2 dirs · ValidationResult_ area — 30 symbols across 4 files (91% cohesion)"
---

# jsonvalidation/models +2 dirs · ValidationResult_

30 symbols | 4 files | 91% cohesion

## When to Use

Use this skill when working on files in:
- `camel-quarkus-jsonvalidation-api/src/main/java/io/github/jeannyil/quarkus/camel/jsonvalidation/beans/ValidationResultHelper.java`
- `camel-quarkus-jsonvalidation-api/src/main/java/io/github/jeannyil/quarkus/camel/jsonvalidation/models/ValidationResult.java`
- `camel-quarkus-jsonvalidation-api/src/main/java/io/github/jeannyil/quarkus/camel/jsonvalidation/models/ValidationResult_.java`
- `camel-quarkus-xmlvalidation-api/src/main/java/io/jeannyil/quarkus/camel/xmlvalidation/beans/ValidationResultHelper.java`

## Key Files

| File | Symbols |
|------|---------|
| `camel-quarkus-jsonvalidation-api/src/main/java/io/github/jeannyil/quarkus/camel/jsonvalidation/beans/ValidationResultHelper.java` | generateKOValidationResult, ValidationResultHelper, errorMessage, generateOKValidationResult |
| `camel-quarkus-jsonvalidation-api/src/main/java/io/github/jeannyil/quarkus/camel/jsonvalidation/models/ValidationResult.java` | JsonAnyGetter, validationResult, value, additionalProperties, getValidationResult, ... |
| `camel-quarkus-jsonvalidation-api/src/main/java/io/github/jeannyil/quarkus/camel/jsonvalidation/models/ValidationResult_.java` | setStatus, status, getStatus, getErrorMessage, errorMessage, ... |
| `camel-quarkus-xmlvalidation-api/src/main/java/io/jeannyil/quarkus/camel/xmlvalidation/beans/ValidationResultHelper.java` | errorMessage, ValidationResultHelper, generateOKValidationResult, generateKOValidationResult |

## Entry Points

- `camel-quarkus-jsonvalidation-api/src/main/java/io/github/jeannyil/quarkus/camel/jsonvalidation/beans/ValidationResultHelper.java::ValidationResultHelper.generateKOValidationResult`
- `camel-quarkus-xmlvalidation-api/src/main/java/io/jeannyil/quarkus/camel/xmlvalidation/beans/ValidationResultHelper.java::ValidationResultHelper.generateKOValidationResult`
- `camel-quarkus-jsonvalidation-api/src/main/java/io/github/jeannyil/quarkus/camel/jsonvalidation/beans/ValidationResultHelper.java::ValidationResultHelper.generateOKValidationResult`
- `camel-quarkus-xmlvalidation-api/src/main/java/io/jeannyil/quarkus/camel/xmlvalidation/beans/ValidationResultHelper.java::ValidationResultHelper.generateOKValidationResult`

## How to Explore

```
analyze(operation:"communities", id:"community-11")
explore(operation:"context", task:"understand jsonvalidation/models +2 dirs · ValidationResult_", format:"gcx")
relations(operation:"usages", target:{symbol:"camel-quarkus-jsonvalidation-api/src/main/java/io/github/jeannyil/quarkus/camel/jsonvalidation/beans/ValidationResultHelper.java::ValidationResultHelper.generateKOValidationResult"}, format:"gcx")
```

_`format: "gcx"` returns the [GCX1 compact wire format](../../docs/wire-format.md) — round-trippable, ~27% fewer tokens than JSON. Drop it for JSON output; agents using `@gortex/wire` or the Go `github.com/gortexhq/gcx-go` package decode either._
