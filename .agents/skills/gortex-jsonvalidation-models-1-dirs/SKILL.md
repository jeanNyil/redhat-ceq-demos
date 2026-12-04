---
name: gortex-jsonvalidation-models-1-dirs
description: "Work in the jsonvalidation/models +1 dirs area — 28 symbols across 4 files (88% cohesion)"
---

# jsonvalidation/models +1 dirs

28 symbols | 4 files | 88% cohesion

## When to Use

Use this skill when working on files in:
- `camel-quarkus-jsonvalidation-api/src/main/java/io/github/jeannyil/quarkus/camel/jsonvalidation/models/ValidationResult.java`
- `camel-quarkus-jsonvalidation-api/src/main/java/io/github/jeannyil/quarkus/camel/jsonvalidation/models/ValidationResult_.java`
- `camel-quarkus-xmlvalidation-api/src/main/java/io/jeannyil/quarkus/camel/xmlvalidation/models/ValidationResult.java`
- `camel-quarkus-xmlvalidation-api/src/main/java/io/jeannyil/quarkus/camel/xmlvalidation/models/ValidationResult_.java`

## Key Files

| File | Symbols |
|------|---------|
| `camel-quarkus-jsonvalidation-api/src/main/java/io/github/jeannyil/quarkus/camel/jsonvalidation/models/ValidationResult.java` | JsonAnySetter |
| `camel-quarkus-jsonvalidation-api/src/main/java/io/github/jeannyil/quarkus/camel/jsonvalidation/models/ValidationResult_.java` | value, name, setAdditionalProperty |
| `camel-quarkus-xmlvalidation-api/src/main/java/io/jeannyil/quarkus/camel/xmlvalidation/models/ValidationResult.java` | validationResult, ValidationResult, setAdditionalProperty, setValidationResult, value, ... |
| `camel-quarkus-xmlvalidation-api/src/main/java/io/jeannyil/quarkus/camel/xmlvalidation/models/ValidationResult_.java` | ValidationResult_, value, getStatus, setAdditionalProperty, errorMessage, ... |

## How to Explore

```
analyze(operation:"communities", id:"community-21")
explore(operation:"context", task:"understand jsonvalidation/models +1 dirs", format:"gcx")
```

_`format: "gcx"` returns the [GCX1 compact wire format](../../docs/wire-format.md) — round-trippable, ~27% fewer tokens than JSON. Drop it for JSON output; agents using `@gortex/wire` or the Go `github.com/gortexhq/gcx-go` package decode either._
