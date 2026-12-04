---
name: gortex-xmlvalidation-routes
description: "Work in the xmlvalidation/routes area — 4 symbols across 1 files (89% cohesion)"
---

# xmlvalidation/routes

4 symbols | 1 files | 89% cohesion

## When to Use

Use this skill when working on files in:
- `camel-quarkus-xmlvalidation-api/src/main/java/io/jeannyil/quarkus/camel/xmlvalidation/routes/SampleXmlValidationApi.java`

## Key Files

| File | Symbols |
|------|---------|
| `camel-quarkus-xmlvalidation-api/src/main/java/io/jeannyil/quarkus/camel/xmlvalidation/routes/SampleXmlValidationApi.java` | configure, logName, SampleXmlValidationApi, camelctx |

## Entry Points

- `camel-quarkus-xmlvalidation-api/src/main/java/io/jeannyil/quarkus/camel/xmlvalidation/routes/SampleXmlValidationApi.java::SampleXmlValidationApi.configure`

## How to Explore

```
analyze(operation:"communities", id:"community-22")
explore(operation:"context", task:"understand xmlvalidation/routes", format:"gcx")
relations(operation:"usages", target:{symbol:"camel-quarkus-xmlvalidation-api/src/main/java/io/jeannyil/quarkus/camel/xmlvalidation/routes/SampleXmlValidationApi.java::SampleXmlValidationApi.configure"}, format:"gcx")
```

_`format: "gcx"` returns the [GCX1 compact wire format](../../docs/wire-format.md) — round-trippable, ~27% fewer tokens than JSON. Drop it for JSON output; agents using `@gortex/wire` or the Go `github.com/gortexhq/gcx-go` package decode either._
