---
name: gortex-io-jeannyil-legume
description: "Work in the io/jeannyil · Legume area — 25 symbols across 3 files (91% cohesion)"
---

# io/jeannyil · Legume

25 symbols | 3 files | 91% cohesion

## When to Use

Use this skill when working on files in:
- `camel-quarkus-datagrid-tester/src/main/java/io/jeannyil/beans/FruitsAndLegumesSetHelper.java`
- `camel-quarkus-datagrid-tester/src/main/java/io/jeannyil/models/Legume.java`
- `camel-quarkus-datagrid-tester/src/main/java/io/jeannyil/models/Legumes.java`

## Key Files

| File | Symbols |
|------|---------|
| `camel-quarkus-datagrid-tester/src/main/java/io/jeannyil/beans/FruitsAndLegumesSetHelper.java` | newLegume, addLegume, FruitsAndLegumesSetHelper, legumesSet |
| `camel-quarkus-datagrid-tester/src/main/java/io/jeannyil/models/Legume.java` | description, obj, equals, getName, setDescription, ... |
| `camel-quarkus-datagrid-tester/src/main/java/io/jeannyil/models/Legumes.java` | legumes, getLegumes, setLegumes, legumes, Legumes.<init> |

## How to Explore

```
analyze(operation:"communities", id:"community-5")
explore(operation:"context", task:"understand io/jeannyil · Legume", format:"gcx")
```

_`format: "gcx"` returns the [GCX1 compact wire format](../../docs/wire-format.md) — round-trippable, ~27% fewer tokens than JSON. Drop it for JSON output; agents using `@gortex/wire` or the Go `github.com/gortexhq/gcx-go` package decode either._
