---
name: gortex-jeannyil-routes-5-dirs
description: "Work in the jeannyil/routes +5 dirs area — 54 symbols across 17 files (92% cohesion)"
---

# jeannyil/routes +5 dirs

54 symbols | 17 files | 92% cohesion

## When to Use

Use this skill when working on files in:
- `camel-quarkus-datagrid-tester/src/main/java/io/jeannyil/constants/DirectEndpointConstants.java`
- `camel-quarkus-datagrid-tester/src/main/java/io/jeannyil/models/ErrorMessage.java`
- `camel-quarkus-datagrid-tester/src/main/java/io/jeannyil/routes/DataGridOperationsRoutes.java`
- `camel-quarkus-datagrid-tester/src/main/java/io/jeannyil/routes/DataGridTesterApi.java`
- `camel-quarkus-datagrid-tester/src/main/java/io/jeannyil/routes/FruitsAndLegumesServiceRoutes.java`
- `camel-quarkus-datagrid-tester/src/main/java/io/jeannyil/routes/GenerateServiceResponseRoutes.java`
- `camel-quarkus-datagrid-tester/src/main/java/io/jeannyil/routes/S3FileUploaderServiceRoutes.java`
- `camel-quarkus-datagrid-tester/src/main/java/io/jeannyil/routes/S3IdempotentConsumerRoute.java`
- `camel-quarkus-jsonvalidation-api/src/main/java/io/github/jeannyil/quarkus/camel/jsonvalidation/routes/HttpErrorRoute.java`
- `camel-quarkus-jsonvalidation-api/src/main/java/io/github/jeannyil/quarkus/camel/jsonvalidation/routes/SampleJsonValidationApi.java`
- `camel-quarkus-jsonvalidation-api/src/main/java/io/github/jeannyil/quarkus/camel/jsonvalidation/routes/ValidateMembershipJSONRoute.java`
- `camel-quarkus-rhoam-webhook-handler-api/src/main/java/io/jeannyil/quarkus/camel/routes/GenerateErrorResponseRoute.java`
- `camel-quarkus-rhoam-webhook-handler-api/src/main/java/io/jeannyil/quarkus/camel/routes/RhoamWebhookEventsHandlerApi.java`
- `camel-quarkus-rhoam-webhook-handler-api/src/main/java/io/jeannyil/quarkus/camel/routes/SendToAMQPQueueRoute.java`
- `camel-quarkus-rhoam-webhook-handler-api/src/main/java/io/jeannyil/quarkus/camel/routes/WebhookPingRoute.java`
- `camel-quarkus-xmlvalidation-api/src/main/java/io/jeannyil/quarkus/camel/xmlvalidation/routes/HttpErrorRoute.java`
- `camel-quarkus-xmlvalidation-api/src/main/java/io/jeannyil/quarkus/camel/xmlvalidation/routes/ValidateMembershipXMLRoute.java`

## Key Files

| File | Symbols |
|------|---------|
| `camel-quarkus-datagrid-tester/src/main/java/io/jeannyil/constants/DirectEndpointConstants.java` | DIRECT_GENERATE_OK_MESSAGE, DirectEndpointConstants, DIRECT_GENERATE_ERROR_MESSAGE |
| `camel-quarkus-datagrid-tester/src/main/java/io/jeannyil/models/ErrorMessage.java` | Override |
| `camel-quarkus-datagrid-tester/src/main/java/io/jeannyil/routes/DataGridOperationsRoutes.java` | DataGridOperationsRoutes, configure, logName |
| `camel-quarkus-datagrid-tester/src/main/java/io/jeannyil/routes/DataGridTesterApi.java` | configure, DataGridTesterApi, logName, camelctx |
| `camel-quarkus-datagrid-tester/src/main/java/io/jeannyil/routes/FruitsAndLegumesServiceRoutes.java` | FruitsAndLegumesServiceRoutes, configure, logName |
| `camel-quarkus-datagrid-tester/src/main/java/io/jeannyil/routes/GenerateServiceResponseRoutes.java` | GenerateServiceResponseRoutes, configure, logName |
| `camel-quarkus-datagrid-tester/src/main/java/io/jeannyil/routes/S3FileUploaderServiceRoutes.java` | S3FileUploaderServiceRoutes, S3_PRODUCER_URI, logName, configure |
| `camel-quarkus-datagrid-tester/src/main/java/io/jeannyil/routes/S3IdempotentConsumerRoute.java` | logName, configure, S3IdempotentConsumerRoute, repo |
| `camel-quarkus-jsonvalidation-api/src/main/java/io/github/jeannyil/quarkus/camel/jsonvalidation/routes/HttpErrorRoute.java` | configure, logName, HttpErrorRoute |
| `camel-quarkus-jsonvalidation-api/src/main/java/io/github/jeannyil/quarkus/camel/jsonvalidation/routes/SampleJsonValidationApi.java` | configure, SampleJsonValidationApi, logName, camelctx |
| `camel-quarkus-jsonvalidation-api/src/main/java/io/github/jeannyil/quarkus/camel/jsonvalidation/routes/ValidateMembershipJSONRoute.java` | ValidateMembershipJSONRoute, configure, logName |
| `camel-quarkus-rhoam-webhook-handler-api/src/main/java/io/jeannyil/quarkus/camel/routes/GenerateErrorResponseRoute.java` | logName, GenerateErrorResponseRoute, configure |
| `camel-quarkus-rhoam-webhook-handler-api/src/main/java/io/jeannyil/quarkus/camel/routes/RhoamWebhookEventsHandlerApi.java` | configure, logName, camelctx, RhoamWebhookEventsHandlerApi |
| `camel-quarkus-rhoam-webhook-handler-api/src/main/java/io/jeannyil/quarkus/camel/routes/SendToAMQPQueueRoute.java` | SendToAMQPQueueRoute, logName, configure |
| `camel-quarkus-rhoam-webhook-handler-api/src/main/java/io/jeannyil/quarkus/camel/routes/WebhookPingRoute.java` | logName, configure, WebhookPingRoute |
| `camel-quarkus-xmlvalidation-api/src/main/java/io/jeannyil/quarkus/camel/xmlvalidation/routes/HttpErrorRoute.java` | configure, HttpErrorRoute, logName |
| `camel-quarkus-xmlvalidation-api/src/main/java/io/jeannyil/quarkus/camel/xmlvalidation/routes/ValidateMembershipXMLRoute.java` | logName, ValidateMembershipXMLRoute, configure |

## Entry Points

- `camel-quarkus-datagrid-tester/src/main/java/io/jeannyil/routes/DataGridOperationsRoutes.java::DataGridOperationsRoutes.configure`
- `camel-quarkus-datagrid-tester/src/main/java/io/jeannyil/routes/S3FileUploaderServiceRoutes.java::S3FileUploaderServiceRoutes.configure`
- `camel-quarkus-datagrid-tester/src/main/java/io/jeannyil/routes/FruitsAndLegumesServiceRoutes.java::FruitsAndLegumesServiceRoutes.configure`
- `camel-quarkus-datagrid-tester/src/main/java/io/jeannyil/routes/GenerateServiceResponseRoutes.java::GenerateServiceResponseRoutes.configure`
- `camel-quarkus-rhoam-webhook-handler-api/src/main/java/io/jeannyil/quarkus/camel/routes/SendToAMQPQueueRoute.java::SendToAMQPQueueRoute.configure`

## How to Explore

```
analyze(operation:"communities", id:"community-7")
explore(operation:"context", task:"understand jeannyil/routes +5 dirs", format:"gcx")
relations(operation:"usages", target:{symbol:"camel-quarkus-datagrid-tester/src/main/java/io/jeannyil/routes/DataGridOperationsRoutes.java::DataGridOperationsRoutes.configure"}, format:"gcx")
```

_`format: "gcx"` returns the [GCX1 compact wire format](../../docs/wire-format.md) — round-trippable, ~27% fewer tokens than JSON. Drop it for JSON output; agents using `@gortex/wire` or the Go `github.com/gortexhq/gcx-go` package decode either._
