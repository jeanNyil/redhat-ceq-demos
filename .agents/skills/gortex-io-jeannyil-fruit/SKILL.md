---
name: gortex-io-jeannyil-fruit
description: "Work in the io/jeannyil · Fruit area — 30 symbols across 4 files (90% cohesion)"
---

# io/jeannyil · Fruit

30 symbols | 4 files | 90% cohesion

## When to Use

Use this skill when working on files in:
- `camel-quarkus-datagrid-tester/src/main/java/io/jeannyil/beans/FruitsAndLegumesSetHelper.java`
- `camel-quarkus-datagrid-tester/src/main/java/io/jeannyil/models/Fruit.java`
- `camel-quarkus-datagrid-tester/src/main/java/io/jeannyil/models/Fruits.java`
- `camel-quarkus-datagrid-tester/src/main/java/io/jeannyil/routes/FruitsAndLegumesCacheInitRoute.java`

## Key Files

| File | Symbols |
|------|---------|
| `camel-quarkus-datagrid-tester/src/main/java/io/jeannyil/beans/FruitsAndLegumesSetHelper.java` | newFruit, fruitsSet, addFruit |
| `camel-quarkus-datagrid-tester/src/main/java/io/jeannyil/models/Fruit.java` | getName, Fruit, description, getDescription, Fruit.<init>, ... |
| `camel-quarkus-datagrid-tester/src/main/java/io/jeannyil/models/Fruits.java` | fruits, setFruits, fruits, getFruits, Fruits.<init> |
| `camel-quarkus-datagrid-tester/src/main/java/io/jeannyil/routes/FruitsAndLegumesCacheInitRoute.java` | fruits, FruitsAndLegumesCacheInitRoute, logName, configure, legumes, ... |

## Entry Points

- `camel-quarkus-datagrid-tester/src/main/java/io/jeannyil/routes/FruitsAndLegumesCacheInitRoute.java::FruitsAndLegumesCacheInitRoute.<init>`
- `camel-quarkus-datagrid-tester/src/main/java/io/jeannyil/routes/FruitsAndLegumesCacheInitRoute.java::FruitsAndLegumesCacheInitRoute.configure`

## How to Explore

```
analyze(operation:"communities", id:"community-3")
explore(operation:"context", task:"understand io/jeannyil · Fruit", format:"gcx")
relations(operation:"usages", target:{symbol:"camel-quarkus-datagrid-tester/src/main/java/io/jeannyil/routes/FruitsAndLegumesCacheInitRoute.java::FruitsAndLegumesCacheInitRoute.<init>"}, format:"gcx")
```

_`format: "gcx"` returns the [GCX1 compact wire format](../../docs/wire-format.md) — round-trippable, ~27% fewer tokens than JSON. Drop it for JSON output; agents using `@gortex/wire` or the Go `github.com/gortexhq/gcx-go` package decode either._
