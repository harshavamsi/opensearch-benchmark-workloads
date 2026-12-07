# otel_unified

A query-only workload with the 43 PPL queries of the Unified Query Set (version 1.22). The queries cover
observability use cases on OpenTelemetry logs and traces, from simple filters to joins:

| Level | Queries | What they do |
|---|---|---|
| 1 | Q1-Q6 | Filter, then count or fetch rows |
| 2 | Q7-Q9 | Group-by count |
| 3 | Q10-Q12 | Time buckets |
| 4-6 | Q13-Q36 | Aggregations, percentiles, distinct counts, full-text, wildcard, regex, rex and spath parsing |
| 7 | Q37-Q38 | patterns and parse |
| 8 | Q39-Q41 | dedup and eventstats |
| 9 | Q42-Q43 | Joins (span to parent span, logs to spans) |

`queries.json` lists each query with its title, the data it reads, the time window and the PPL text of the set.

The workload does not include a corpus. Index your data first, then run the queries against it. The PPL endpoint
(`/_plugins/_ppl`, SQL plugin) must be installed.

## Data

The queries read three indices.

Logs (`logs_index`):

| Field | Type |
|---|---|
| `timestamp` | date |
| `service_name`, `severity_text`, `trace_id`, `span_id`, `k8s_pod_name` | keyword |
| `severity_number` | integer (17 and up = error, 13 and up = warning) |
| `body` | text |

Spans (`spans_index`):

| Field | Type |
|---|---|
| `timestamp` | date (span start) |
| `service_name`, `span_name`, `http_route`, `service_version`, `session_id` | keyword |
| `trace_id`, `span_id`, `parent_span_id` | keyword (root span: `parent_span_id` = `''`) |
| `span_kind` | keyword (`Server`, `Consumer`, ...) |
| `status_code` | keyword (`Error`, ...) |
| `duration_ns` | long |

Logs with the OTel v1.2 mapping (`qlogs_index`): the same logs, with the fields `@timestamp`, `body`,
`severityText`, `resource.attributes.k8s.pod.name`, `resource.attributes.k8s.namespace.name` and
`attributes.cluster.region`. It can be the same index as `logs_index` if that index has these fields.

Some literal values are in the queries: services `checkout`, `frontend`, `frontend-proxy` and `cart` (the
OpenTelemetry demo), and the route `/api/checkout`. Q38 parses proxy access lines of the form
`logtype=ws:access http_status=200 method=GET uri="/api/cart?..." bytes=24 duration_ms=2 ...`.

## Time windows

All windows end at `next_day` 00:00. Set `day`, `next_day` and `d7` so that the windows hold data.

| Window in the set | Window in this workload |
|---|---|
| 10m, 15m, 1h, 6h, 10h | `day` 23:50, 23:45, 23:00, 18:00, 14:00 to `next_day` 00:00 |
| 24h | `day` 00:00 to `next_day` 00:00 |
| 7 days | `d7` 00:00 to `next_day` 00:00 |
| Q43, start of the spans side | `day` 22:55 (1h window minus 5 minutes) |

Each measured request of a query sends the same text.

## Parameters

| Parameter | Default | Meaning |
|---|---|---|
| `logs_index` | `otel-logs` | logs index or pattern |
| `spans_index` | `otel-spans` | spans index or pattern |
| `qlogs_index` | `otel-logs-v12` | logs with the OTel v1.2 mapping |
| `day` | `2026-01-07` | last day of the data |
| `next_day` | `2026-01-08` | the day after `day` |
| `d7` | `2026-01-01` | first day of the 7-day window |
| `service` | `cart` | a service with at least 1 % of the records |
| `err_service` | `payment` | a service with error logs in the window |
| `route` | `/api/products` | an HTTP route of `frontend` server spans |
| `trace_id` | 32 zeros | a trace with 5-50 logs and 5-200 spans in the window |
| `term` | `retry` | a full-text term (about 0.01-1 % of logs) |
| `phrase` | `connection refused` | a two-word phrase |
| `frag` | `deadline` | a lowercase substring for LIKE and ILIKE |
| `regex` | `refused\|deadline` | a regular expression with the same result in RE2 and Java |
| `warmup_iterations` | `1` | warmup requests per query |
| `test_iterations` | `3` | measured requests per query |
| `request_timeout` | `300` | request timeout in seconds |

Values go inside PPL string literals: do not use `'` or `"` in them.

## Running

```
opensearch-benchmark execute-test --pipeline=benchmark-only --target-hosts=<host:port> \
  --workload=otel_unified \
  --workload-params='logs_index:my-logs,spans_index:my-spans,qlogs_index:my-logs,day:2026-01-07,next_day:2026-01-08,d7:2026-01-01'
```

The joins Q42 and Q43 can need much memory on large data. To leave them out, add
`--exclude-tasks="q42-service-dependency-call-counts-child-to-parent-j,q43-error-logs-inside-checkout-requests-by-service-o"`.
