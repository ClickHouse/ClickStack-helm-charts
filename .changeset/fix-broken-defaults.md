---
"helm-charts": patch
---

fix: defaults that broke real installs. The default `MONGO_URI` names the MongoDB replica set, so HyperDX reconnects after a primary failover instead of failing with `MongoServerSelectionError` until it restarts. The collector only gets a Prometheus remote write endpoint when the chart configured the in-cluster ClickHouse to receive it, so external ClickHouse and `clickstack.promql.enabled: false` no longer send metrics to a missing handler. With `OTLP_AUTH_TOKEN` set, HyperDX sends the token with its own telemetry instead of getting 401 from the collector. `clickstack.ingress.spec` now supports template expressions, which the ALB example relies on, and the example's collector ingress points at the collector Service.
