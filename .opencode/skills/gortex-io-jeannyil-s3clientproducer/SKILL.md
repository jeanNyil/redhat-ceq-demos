---
name: gortex-io-jeannyil-s3clientproducer
description: "Work in the io/jeannyil · S3ClientProducer area — 25 symbols across 3 files (100% cohesion)"
---

# io/jeannyil · S3ClientProducer

25 symbols | 3 files | 100% cohesion

## When to Use

Use this skill when working on files in:
- `camel-quarkus-datagrid-tester/src/main/java/io/jeannyil/beans/FruitsAndLegumesSetHelper.java`
- `camel-quarkus-datagrid-tester/src/main/java/io/jeannyil/configurations/InfinispanIdempotentRepo.java`
- `camel-quarkus-datagrid-tester/src/main/java/io/jeannyil/configurations/S3ClientProducer.java`

## Key Files

| File | Symbols |
|------|---------|
| `camel-quarkus-datagrid-tester/src/main/java/io/jeannyil/beans/FruitsAndLegumesSetHelper.java` | ApplicationScoped, Named |
| `camel-quarkus-datagrid-tester/src/main/java/io/jeannyil/configurations/InfinispanIdempotentRepo.java` | createInfinispanIdempotentRepo, idempotencyCache, remoteCacheManager, InfinispanIdempotentRepo, Produces |
| `camel-quarkus-datagrid-tester/src/main/java/io/jeannyil/configurations/S3ClientProducer.java` | pathStyleAccess, trustCertificatePem, accessKey, buildHttpClient, region, ... |

## Entry Points

- `camel-quarkus-datagrid-tester/src/main/java/io/jeannyil/configurations/S3ClientProducer.java::S3ClientProducer.s3Client_L89`
- `camel-quarkus-datagrid-tester/src/main/java/io/jeannyil/configurations/S3ClientProducer.java::S3ClientProducer.buildHttpClient`
- `camel-quarkus-datagrid-tester/src/main/java/io/jeannyil/configurations/S3ClientProducer.java::S3ClientProducer.trustManagersFromPem`
- `camel-quarkus-datagrid-tester/src/main/java/io/jeannyil/configurations/InfinispanIdempotentRepo.java::InfinispanIdempotentRepo.createInfinispanIdempotentRepo`

## How to Explore

```
analyze(operation:"communities", id:"community-1")
explore(operation:"context", task:"understand io/jeannyil · S3ClientProducer", format:"gcx")
relations(operation:"usages", target:{symbol:"camel-quarkus-datagrid-tester/src/main/java/io/jeannyil/configurations/S3ClientProducer.java::S3ClientProducer.s3Client_L89"}, format:"gcx")
```

_`format: "gcx"` returns the [GCX1 compact wire format](../../docs/wire-format.md) — round-trippable, ~27% fewer tokens than JSON. Drop it for JSON output; agents using `@gortex/wire` or the Go `github.com/gortexhq/gcx-go` package decode either._
