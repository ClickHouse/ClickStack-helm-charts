# helm-charts

## 3.9.2

### Patch Changes

- 0c0b24f: chore: bump ClickHouse server and keeper images to 26.8.78.4-alpine
- 2c066ad: fix: defaults that broke real installs. The default `MONGO_URI` names the MongoDB replica set, so HyperDX reconnects after a primary failover instead of failing with `MongoServerSelectionError` until it restarts. The collector only gets a Prometheus remote write endpoint when the chart configured the in-cluster ClickHouse to receive it, so external ClickHouse and `clickstack.promql.enabled: false` no longer send metrics to a missing handler. With `OTLP_AUTH_TOKEN` set, HyperDX sends the token with its own telemetry instead of getting 401 from the collector. `clickstack.ingress.spec` now supports template expressions, which the ALB example relies on, and the example's collector ingress points at the collector Service.
- 7097637: chore: update appVersion to 2.49.0

## 3.9.1

### Patch Changes

- 4afcefe: chore: bump ClickHouse server and keeper images to 26.8.64.6-alpine
- 8a9aaf3: chore: update appVersion to 2.48.0

## 3.9.0

### Minor Changes

- a879863: feat: `clickstack.opamp.enabled` (default `true`) controls whether the OTel collector is managed over OpAMP. Set it to `false` with the HyperDX EE image: EE's OpAMP server only manages ClickStack Cloud collectors, so on the chart the collector crashlooped waiting for config. With `false` the collector runs standalone from its built-in config and the app no longer exposes the OpAMP port. The standalone collector does not check HyperDX ingestion keys, so set `clickstack.secrets.OTLP_AUTH_TOKEN` to require a bearer token on OTLP. Existing installs are unchanged.

### Patch Changes

- 87f5aef: chore: bump ClickHouse server and keeper images to 26.8.51.4-alpine
- 7333210: fix: every grant on a ClickHouse user now applies. A `grants` list under `clickhouse.cluster.spec.settings.extraUsersConfig.users` rendered as repeated `<grants>` elements, and ClickHouse applied only the first one, so a user with several grants was missing permissions with no error. The chart now renders the list as one `grants` block with all its queries. Lists of `{query: ...}` maps, plain query strings and an existing `grants: {query: [...]}` block all work. Before upgrading, check each user's grants list: entries after the first take effect for the first time.
- 69bc658: chore: update appVersion to 2.47.0

## 3.8.0

### Minor Changes

- d6d89a9: feat: rename the top-level `hyperdx` values key to `clickstack`. Values files that still use `hyperdx` keep working and get a deprecation warning in the install notes; where both keys set the same value, `hyperdx` wins.
- 3dd7921: feat: add `clickstack.dashboards.includeReleaseNamespace` (default `true`, unchanged behaviour). Set it to `false` with `clickstack.dashboards.namespaces: [<ns>]` to confine the dashboard watcher, and its ConfigMap read access, to the listed namespaces: the chart then renders a namespaced Role and RoleBinding in each listed namespace, no ClusterRole, and nothing in the release namespace. Those objects are named `<fullname>-<release namespace>-dashboard-provisioner-scoped`, distinct from the RoleBindings the cross-namespace mode renders, so the flag can be flipped either way on an existing install: no upgrade has to change an existing RoleBinding's `roleRef`. The render fails if it is `false` with no namespaces listed, or with inline `configMaps` while the release namespace is not watched.

## 3.7.0

### Minor Changes

- 3827716: feat: add PromQL support behind `hyperdx.promql.enabled` (on by default). Sets `ENABLE_PROMQL` and `NEXT_PUBLIC_ENABLE_PROMQL`, adds a PromQL default source on the `metrics_ts` TimeSeries table, and configures ClickHouse with Prometheus remote write/read handlers, the `prometheus_api_v1` HTTP handler and `allow_experimental_time_series_table` on the default profile, and grants the `app` user `CREATE TEMPORARY TABLE` so the handler can evaluate queries. The ClickHouse settings need ClickHouse 26.6 or newer and are skipped automatically on older image tags.

### Patch Changes

- 8a312e9: chore: chart metadata now points at the ClickHouse/ClickStack-helm-charts repo instead of the old hyperdxio/helm-charts location, and adds an icon, keywords and Artifact Hub category so both charts show up properly on Artifact Hub.
- 9f9aedf: fix: raise the dashboard watcher's default memory to a 128Mi limit and a 64Mi request (were 64Mi and 32Mi). At 64Mi the `kiwigrid/k8s-sidecar` watcher was OOMKilled about once a minute even with only a few small dashboards, so its initial sync never finished and the pod never became Ready; at 128Mi its working set stayed near 72Mi with a 95Mi peak and it did not restart. Override `hyperdx.dashboards.resources` to keep the old values.
- b37d395: docs: the READMEs now show how to install both charts from GHCR (`oci://ghcr.io/clickhouse/charts`) as well as from the Helm repo.
- 6403f07: chore: update appVersion to 2.46.0

## 3.6.0

### Minor Changes

- 0abc547: fix: fail rendering when a 1.x value the chart no longer reads is still set (for example `hyperdx.replicas`, `mongodb.password`, `hyperdx.frontendUrl`, `hyperdx.ingress.tls`, the `otel:` block), listing each key with its replacement. Before, these were ignored and the chart fell back to its defaults, including default database passwords. Values files that still carry any of these keys must drop or move them before upgrading.

  fix: `hyperdx.podDisruptionBudget` now defaults to `maxUnavailable: 1` instead of `minAvailable: 1`, which blocked node drains on a single replica. Set `minAvailable` or `maxUnavailable` to override.

  docs: the upgrade guide now points `hyperdx.appUrl` and `hyperdx.frontendUrl` at `hyperdx.config.FRONTEND_URL`, and lists the moved ingress and deployment keys.

- 5dbebec: Automatically roll HyperDX pods when the chart-managed ConfigMap or Secret content changes. The first upgrade containing this change adds checksum annotations and triggers a one-time HyperDX rollout.

  The bundled otel-collector now rolls on every `helm upgrade`, so it picks up changes to `clickstack-config` and `clickstack-secret` such as a new `CLICKHOUSE_PASSWORD`.

### Patch Changes

- fb991e6: fix: stop the HyperDX UI sending its own telemetry to the in-cluster collector address, which browsers can't reach (#110, #158). `HDX_EXPORTER_ENABLED` now defaults to on only when `hyperdx.config.NEXT_PUBLIC_OTEL_EXPORTER_OTLP_ENDPOINT` is set to a browser-reachable collector URL. This also turns off the Next.js server's own telemetry by default; set `HDX_EXPORTER_ENABLED: "true"` to keep it.
- 7bd924f: chore: bump ClickHouse server and keeper images to 26.8.37.168-alpine
- 789c949: fix(clickstack): start the check-alerts CronJob through `bin/hyperdx` on HyperDX images 2.22.0 and newer, so the task loads the image's own self-telemetry preload. Images built after the switch to the ClickStack Node SDK need this. Older image tags keep their previous command.
- b1e7326: fix: raise the system log table TTL from 7 to 30 days to match the ClickHouse operator's `systemLogsTTLDays` default (ClickHouse/clickhouse-operator#329). ClickHouse recreates each system table whose TTL changed and keeps the old rows in `system.<table>_0`; drop those once you no longer need them.
- f33c69b: chore: update appVersion to 2.45.0
- de4ecc9: fix: fail rendering when the removed 1.x `hyperdx.usageStatsEnabled` key is set, instead of ignoring it and leaving usage stats on. Set `hyperdx.config.USAGE_STATS_ENABLED: "false"` to opt out. The upgrade guide now lists the other 1.x `hyperdx.*` keys that moved.

## 3.5.0

### Minor Changes

- ead1ee7: fix: bump the default ClickHouse server image to `26.8.36.3-alpine` (from `25.7-alpine`) for a security fix, and pin ClickHouse Keeper to `clickhouse/clickhouse-keeper:26.8.36.3-alpine` instead of the operator's `latest` default

### Patch Changes

- e2c4be5: feat: update the default HyperDX sources to match the current source schema (only applies to new installs; existing sources are not modified)

  - Traces: set `spanEventsValueExpression: "Events"` and `spanLinksValueExpression: "Links"` so span events (including exceptions) and span links are shown
  - Metrics: register the `summary` and `exponential histogram` metric tables
  - Remove fields HyperDX ignores for each source kind (e.g. log-style fields on the Sessions source, stray `_id`/`id` keys in `metricTables`)

## 3.4.0

### Minor Changes

- b39c38a: fix(clickstack): bound ClickHouse server log and system log table growth on the data volume

  The ClickHouse operator defaults to `logger.level: trace` with 50 x 1000M rotated log files, and enables `query_log`, `part_log`, `text_log`, `metric_log` and `asynchronous_metric_log` without a TTL. Both are written to the ClickHouse data volume, so the chart's 10Gi default fills up within days of light use, after which the OTel collector drops every batch. The chart now sets `clickhouse.cluster.spec.settings.logger` to `information` / `100M` / 10 files and adds a 7 day TTL to those five system tables via `extraConfig`. Override either block in your values to keep more history.

  On upgrade, ClickHouse recreates each system table whose TTL changed and keeps the old rows in `system.<table>_0`; drop those once you no longer need them.

- 1592f4f: feat: add dashboard provisioning via a k8s-sidecar that discovers ConfigMaps labeled `hyperdx.io/dashboard: "true"`. Discovery is scoped to the release namespace by default (a namespaced Role, no cluster-wide access); set `hyperdx.dashboards.namespaces` to also watch specific namespaces, or `hyperdx.dashboards.namespaces: [ALL]` for cluster-wide discovery. Requires hyperdxio/hyperdx#1962 (file-based dashboard provisioner).

### Patch Changes

- 8899b96: Bump `js-yaml` from ^4.2.0 to ^5.4.1 for the release tooling (`update-chart-versions.js`, `extract-release-notes.js`). No chart changes. Both scripts continue to work via the v5 CJS build; a new `version-script-smoke` CI job now exercises them at PR time so future dependency bumps cannot break releases silently. Also restores consistency between `package.json` and `yarn.lock`, which had drifted on main.
- f84b6bd: Clear all 7 dependency advisories in the release tooling. No chart changes.

  `js-yaml` 3.14.1 → 3.15.2: a second copy pulled in transitively via
  `@changesets/cli` → `read` → `parse`, carrying 3 highs and 2 moderates
  (quadratic CPU in merge-key/`!!omap` handling, prototype pollution in `<<`).
  The direct `js-yaml@^5.4.1` dependency was already fine; this is the older copy
  the range already allowed to move.

  `tmp` 0.0.33 → 0.2.7 via a `resolutions` override, clearing a high path
  traversal (`<0.2.6`) and a low symlink issue. `external-editor` declares
  `tmp@^0.0.33`, and a caret on a `0.0.x` version is semver-equivalent to
  `=0.0.33`, so this cannot be re-resolved without the override. It calls only
  `tmp.tmpNameSync()`, which 0.2.x still exports.

  Both are reachable only through the release/changeset tooling, never at chart
  render time.

- 573b600: chore: update appVersion to 2.38.0
- bcf87e8: chore: update appVersion to 2.39.1
- 5210ba5: feat: allow setting podLabels on hyperdx Pods

## 3.3.0

### Minor Changes

- 359d747: feat(clickstack): surface ClickHouse table TTL as configurable values

  Defaults and documents `HYPERDX_OTEL_EXPORTER_TABLES_TTL` (720h) in `hyperdx.config`, and documents the per-signal overrides (`HYPERDX_OTEL_EXPORTER_LOGS_TTL` / `_TRACES_TTL` / `_METRICS_TTL` / `_SESSIONS_TTL`) plus `HYPERDX_OTEL_EXPORTER_RECONCILE_TABLE_TTL`. Operators can now set ClickHouse data retention per signal — e.g. keep logs and traces for 6 months for compliance while metrics stay short — without hand-crafting collector env vars. The per-signal overrides and reconcile need collector image 2.36.0 or newer, which is the chart's current default.

- 0ab5316: Point the HyperDX readiness probe at the new Mongo-aware `/ready` endpoint and make both probe paths configurable.

  `/ready` (added in HyperDX 2.36.0, see hyperdxio/hyperdx#2968) returns 503 until the API's MongoDB connection is established, so pods that cannot serve Mongo-backed requests are removed from Service endpoints instead of staying Ready indefinitely (hyperdxio/hyperdx#2966). The liveness probe stays on `/health`, which remains a pure process-liveness check.

  New values: `hyperdx.deployment.livenessProbe.path` (default `/health`) and `hyperdx.deployment.readinessProbe.path` (default `/ready`). If you pin `hyperdx.deployment.image.tag` to a version older than 2.36.0, set `readinessProbe.path: /health` — those images do not serve `/ready`.

### Patch Changes

- d00e133: ci: attach the matching CHANGELOG.md section to each GitHub release. The release workflow now extracts the released version's changelog section into `charts/clickstack/RELEASE_NOTES.md` and passes it to chart-releaser via `release-notes-file`, instead of publishing releases with only the chart description as the body.
- 49f2c5a: chore: update appVersion to 2.36.0

## 3.2.0

### Minor Changes

- 1719eee: Add optional pod and container security contexts for the HyperDX Deployment, wait-for-mongodb init container, and check-alerts CronJob.
- 343163d: Add explicit `hyperdx.deployment.deploymentAnnotations` and `hyperdx.deployment.podAnnotations` values while preserving `hyperdx.deployment.annotations` as a deprecated pod annotation alias. When both pod annotation values contain the same key, `podAnnotations` takes precedence.

### Patch Changes

- 092f92e: chore: update appVersion to 2.34.0
- a61b0e0: chore: update appVersion to 2.35.0

## 3.1.1

### Patch Changes

- ebbda51: chore: update appVersion to 2.32.0

## 3.1.0

### Minor Changes

- aacd0a3: feat: restore inline custom OTEL collector config support (HDX-4879)

  Adds `global.otelCollector.customConfig` to the clickstack chart, restoring
  the `otel.customConfig` capability that was lost in the v3 migration to the
  official OpenTelemetry Collector subchart. When set, the config is rendered
  into the `clickstack-otel-custom-config` ConfigMap, mounted at
  `/etc/otelcol-contrib/custom/custom.config.yaml`, and exposed to the
  collector via the `CUSTOM_OTELCOL_CONFIG_FILE` environment variable so it is
  merged on top of the built-in configuration in both OpAMP supervisor and
  standalone mode. Collector pods restart automatically when the config
  changes via a `checksum/custom-config` pod annotation.

## 3.0.2

### Patch Changes

- efc978a: chore(deps): bump clickhouse-operator-helm to v0.0.7

  Also bumps the clickstack-operators chart to 1.1.0 so the updated
  dependency is published. Operator v0.0.7 no longer drops a non-empty
  Atomic `default` database during Replicated conversion
  (clickhouse-operator#255), which is why the earlier
  `enableDatabaseSync: false` workaround is not needed.

- efc978a: fix(clickhouse): set explicit container resources for the ClickHouse server

  The clickhouse-operator applies a small default resource block (512Mi memory,
  request == limit as of operator v0.0.6) when none is provided. That is too low
  for the full ClickStack schema (many materialized views) and caused the
  ClickHouse server to OOMKill (exit 137) and crash-loop under ingestion plus
  background merges. The chart now sets explicit `containerTemplate.resources`
  (2Gi memory, 500m CPU request) which can be overridden per environment.

- dd5bd6f: chore: update appVersion to 2.30.1

## 3.0.1

### Patch Changes

- ca8c0dc: fix: align otel-collector image tag with chart appVersion
- 3786bbe: chore: update appVersion to 2.28.0
- 7ffc1ad: chore: update appVersion to 2.29.0

## 3.0.0

### Major Changes

- ba56472: Add configurable Service api port, optional HPA, NetworkPolicy, and ServiceAccount templates using an `enabled` + passthrough `spec` pattern. Replace the nginx-centric Ingress template with a passthrough `annotations` + `spec` pattern that supports any ingress controller (nginx, ALB, Traefik, etc.); keep `additionalIngresses` as a power feature. Support `secrets: null` to skip `clickstack-secret` creation for deployments that manage secrets externally.

  **Breaking:** The Ingress values schema has changed. The old values (`host`, `path`, `pathType`, `tls.enabled`, `proxyBodySize`, etc.) are replaced by `annotations` and `spec` passthrough fields. Users with `ingress.enabled: true` must update their values. See the updated ALB example and documentation.

### Minor Changes

- 63458a5: Expose hyperdx.deployment.initContainers, volumes, and volumeMounts passthrough fields for injecting additional init containers, pod-level volumes, and container-level volume mounts into the HyperDX Deployment. Defaults are empty lists, so existing values files render unchanged.

### Patch Changes

- b617e54: chore: update appVersion to 2.22.1
- d120566: chore: update appVersion to 2.23.0
- e3ceeec: chore: update appVersion to 2.24.1
- cac1ea5: chore: update appVersion to 2.27.0
- a6d3607: chore: update default sources based on new schema changes

## 2.1.1

### Patch Changes

- 00897b5: Make the `-app` suffix on HyperDX Deployment and Service names conditional on `fullnameOverride`. When `fullnameOverride` is set, the suffix is omitted so users get full control over resource naming. The default behavior (no override) is unchanged.

## 2.1.0

### Minor Changes

- a615199: Add `additionalManifests` value for deploying arbitrary Kubernetes objects (NetworkPolicy, HPA, ServiceAccount, PodMonitor, ALB Ingress, etc.) alongside the chart. See docs/ADDITIONAL-MANIFESTS.md for usage and examples.

### Patch Changes

- 6f29e73: fix: combine ClickHouse app user grants into single query

## 2.0.0

### Major Changes

- d17b156: Replace inline MongoDB, ClickHouse, and OTEL Collector templates with operator-managed subcharts. See docs/UPGRADE.md for migration instructions.

### Patch Changes

- 92ed474: chore: update appVersion to 2.22.0

## 1.1.2

### Patch Changes

- 4346be3: chore: update appVersion to 2.19.0
- 4346be3: feat: add `createLegacySchema` config to otel service

## 1.1.1

### Patch Changes

- 11713d6: fix default values for USAGE_STATS_ENABLED and RUN_SCHEDULED_TASKS_EXTERNALLY
- e22ecdd: chore: bump MongoDB version to 5.0.32

## 1.1.0

### Minor Changes

- 8fcee9a: Supports passing additional arguments to the check-alerts task. This allows setting the concurrency and sourceTimeoutMs through helm.

## 1.0.1

### Patch Changes

- 427edc5: chore: pull otel collector from the clickstack repo
- 0336c7a: chore: update appVersion to 2.8.0

## 1.0.0

### Major Changes

- edd8cc9: MIGRATION: Rename + Release chart `clickstack` (v1.0.0)

## 0.8.4

### Patch Changes

- 444109c: Further fixes to the cronjob to use the correct path and version.

## 0.8.3

### Patch Changes

- 3e18303: Fixes the alert cron job template so newer version image tags will use the updated command to start the task.

## 0.8.2

### Patch Changes

- e97c3d4: chore: update appVersion to 2.7.1

## 0.8.1

### Patch Changes

- 521b5a1: refactor: Parameterize hyperdx-deployment initContainer image and pullPolicy
- db5d20f: chore: update appVersion to 2.7.0

## 0.8.0

### Minor Changes

- 6bafe5c: feat: implement safe clickhouse upgrade process + resource limits support
- 6bafe5c: chore: bump clickhouse to v25.7

### Patch Changes

- ec2d5b2: fix: pin busybox image digest and add pull policy for init container

## 0.7.3

### Patch Changes

- 38e5d05: chore: update appVersion to 2.4.0
- 910ae39: chore: update appVersion to 2.5.0
- 9b374cb: chore: update appVersion to 2.6.0

## 0.7.2

### Patch Changes

- d13a098: feat: support custom otelcol config
- 3a36cf3: chore: update appVersion to 2.2.1

## 0.7.1

### Patch Changes

- 268c6e0: fix: Better backwards compatibility for app url for existing deployments

## 0.7.0

### Minor Changes

- 10737b0: fix: Allow for frontend url to be explicitly configured

### Patch Changes

- 33e0405: feat: Add secret support for default connections and sources

## 0.6.9

### Patch Changes

- 0f05519: chore: update appVersion to 2.1.2
- 2a8dac4: chore: Update appVersion to 2.1.1
- 76c6da5: feat: add livenessProbe and readinessProbe for services
- a06f212: feat: allows customizing additional ingresses service names to route to the correct otel collector service (with README update)
- 862b81f: feat: Add support for image pull secrets in deployments
- a06f212: feat: allows specifying ingress path and pathType for different ingress controllers
- 4a5194f: feat: option to keep all services PVCs when uninstalling helm

## 0.6.8

### Patch Changes

- 9db1d33: fix: rename CRON_IN_APP_DISABLED to RUN_SCHEDULED_TASKS_EXTERNALLY

## 0.6.7

### Patch Changes

- c2ffc45: chore: Update appVersion to 2.0.6
- c0d70d5: fix: update the new entrypoint since v2.0.2 (alert cronjob)

## 0.6.6

### Patch Changes

- b6ab8ff: feat: support set replica and resources for otel-collector
- f9c8a4c: feat: improve availability of HyperDX pods

## 0.6.5

### Patch Changes

- 40f2e89: feat: support servicetype and annotations for clickhouse svc

## 0.6.4

### Patch Changes

- d8ca4db: chore: Remove NEXT_PUBLIC_URL from configmap as it is not needed
- 46a37c6: feat: support nodeSelector and toleration
- b5881bd: fix: Update FRONTEND_URL to be dynamic w/ingress
- b82c57d: fix: Allow for configurable service type + annotations

## 0.6.3

### Patch Changes

- 39d37c5: fix if condition typo
- 3d75672: fix: Fix pathType for ingress

## 0.6.2

### Patch Changes

- d0650ed: Allows setting custom ingressClassName and annotations for the HyperDX application ingress.

## 0.6.1

### Patch Changes

- c117d72: fix: Allow for custom otel collector environment variables

## 0.6.0

### Minor Changes

- 7b964f1: Allow defining additional ingresses so resources outside of the HyperDX application can accept traffic outside of the cluster.
- 1541c5f: feat: refactor image value + bump default tag to 2.0.0

### Patch Changes

- cec5983: enable using remote mongodb

## 0.5.2

### Patch Changes

- 9493843: fix: relocate mongodb volume persistence field + handle the case when CH pvc is disabled
- 4e246da: feat: add 'clickhouseUser' and 'clickhousePassword' otel settings
- 8608668: chore: Remove snapshot tests and replace with assertions
