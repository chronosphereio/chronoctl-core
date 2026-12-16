# Releases

## Unreleased

## v1.40.0

### Added
* Add `vercel` config to `v1/config/ExternalConnection`, which holds a Vercel access token, and the `VERCEL` value to the `--connection-types` filter of `external-connections list`.
* Add `apollo` config to `v1/config/ExternalConnection`, which holds an Apollo GraphOS graph API key, and the `APOLLO` value to the `--connection-types` filter of `external-connections list`.
* Add `confluent_cloud` config to `v1/config/ExternalConnection`, which holds the ID and secret of a Confluent Cloud API key, and the `CONFLUENT_CLOUD` value to the `--connection-types` filter of `external-connections list`.
* Add the `CLICKHOUSE_CLOUD` value to the `--connection-types` filter of `external-connections list`.
* Add `servicenow` config to `v1/config/ExternalConnection`, which holds a ServiceNow instance host and the ID and secret of an OAuth client registered on it, and the `SERVICENOW` value to the `--connection-types` filter of `external-connections list`.
* Add `gitlab` config to `v1/config/ExternalConnection`, which holds a GitLab.com personal, project, group or service-account access token with the `read_api` scope.
* Add `github` config to `v1/config/ExternalConnection`, which holds a GitHub personal access token (classic), and the `GITHUB` value to the `--connection-types` filter of `external-connections list`.
* Add `fastly` config to `v1/config/ExternalConnection`, which holds a Fastly API token.
* Add `temporal_cloud` config to `v1/config/ExternalConnection`, which holds a Temporal Cloud API key, and the `TEMPORAL_CLOUD` value to the `--connection-types` filter of `external-connections list`.
* Add the `GITLAB` and `FASTLY` values to the `--connection-types` filter of `external-connections list`.
* Add output-only `source_system` to `v1/config/SLO`, recording the system an SLO came from, such as Terraform, Chronoctl, the UI or the API.
* Add listing the muting rules that apply to each monitor to `unstable/state`. Available to library consumers only.
* Add `mute_status` and `monitor_severity` filters to `v1/state` monitor statuses. Available to library consumers only.

### Changed
* Update the documentation of `notification_policy_slug` on `v1/config/Monitor`, the ClickHouse Cloud key secret on `v1/config/ExternalConnection`, and the label filter `match_strategy` in `v1/state`; no functional changes.

### Removed
* Remove the deprecated `series` on `unstable/state` monitor status signal statuses and the `include_series_statuses` query parameter on the monitor status list endpoint. Available to library consumers only.

## v1.39.0

### Added
* Add `blazemeter` config to `v1/config/ExternalConnection`, which holds the ID and secret of a BlazeMeter Performance Testing API key, and the `BLAZEMETER` value to the `--connection-types` filter of `external-connections list`.
* Add `circleci` config to `v1/config/ExternalConnection`, which holds a CircleCI personal API token or a Read-level OAuth token, and the `CIRCLECI` value to the `--connection-types` filter of `external-connections list`.
* Add `clickhouse_cloud` config to `v1/config/ExternalConnection`, which holds the ID and secret of a ClickHouse Cloud API key.
* Add `salesforce` config to `v1/config/ExternalConnection`, which holds a Salesforce org's My Domain host and the consumer key and secret of its External Client App, and the `SALESFORCE` value to the `--connection-types` filter of `external-connections list`.
* Add `anthropic` config to `v1/config/ExternalConnection`, which holds an Anthropic organization Admin API key, and the `ANTHROPIC` value to the `--connection-types` filter of `external-connections list`.
* Add `fivetran` config to `v1/config/ExternalConnection`, which holds the key and secret of a Fivetran API key, and the `FIVETRAN` value to the `--connection-types` filter of `external-connections list`.
* Add a `label_matchers` filter to listing `v1/config/SLO`, and a matching `--label-matchers` flag to `slos list`. Each entry is `name=value` or `name!=value`; all entries must hold for an SLO to be returned.

### Changed
* Update the documentation of the Slack fields of `v1/config/Notifier` and `v1/config/ExternalConnection`; no functional changes.

## v1.38.0

### Added
* Add `blazemeter_api_monitoring` config to `v1/config/ExternalConnection`, which holds a BlazeMeter API Monitoring (formerly Runscope) access token, and the `BLAZEMETER_API_MONITORING` value to the `--connection-types` filter of `external-connections list`.
* Add read-only `xcor_slack_app` config to `v1/config/ExternalConnection`, for an install of the XCOR Slack app into a Slack workspace or Enterprise Grid org, and the `XCOR_SLACK_APP` value to the `--connection-types` filter of `external-connections list`.
* Add output-only `source_system` to `v1/config/Monitor`, recording the system a monitor came from, such as Terraform, Chronoctl, the UI or the API.
* Add `AISRE_AGENT_UNITS` resource to `v1/config/ConsumptionBudget`.
* Add `firing_status` to `v1/state` monitor statuses. Available to library consumers only.

### Changed
* `v1/state` `monitor-statuses` now returns a passing entry, with a `RESOLVED` firing status, for each monitor in `monitor_slugs` that has no firing alert matching the filters, and its collection and team filters count only alerts from matching monitors. Available to library consumers only.

## v1.37.0

### Added
* Add support for resource `v1/config/Notebook` and the `notebooks` commands.
* Add output-only `source_system` to `v1/config/Dashboard`, recording the system a dashboard came from, such as Terraform, Chronoctl, the UI or the API.
* Add a `monitor-statuses` endpoint to `v1/state`, which lists monitors with at least one firing alert and how they are firing. Available to library consumers only.
* Add `list-test-notification-recipients` and `send-test-notification` monitor endpoints to `unstable/state`. Available to library consumers only.
* Add a `dashboards import-from-classic` command, which converts a classic dashboard into a Dashboard through `POST /api/v1/config/dashboards:importFromClassic`. `-f` takes classic dashboard JSON or a single `ClassicDashboard` manifest, such as `classic-dashboards read` output; `--collection-slug`, `--name` and `--slug` override the manifest's fields.

### Removed
* Remove resource `v1/config/SyntheticTest` and the `synthetic-tests` commands. The endpoints are no longer part of the public API. **This is a breaking change**.
* Rename the generated `statev1` rule evaluation severity model type (`RuleEvaluationSeverity` becomes `Statev1RuleEvaluationSeverity`). Available to library consumers only. **This is a breaking change**.

## v1.36.0

### Added
* Add support for resource `v1/config/CommandCenterGroup` and the `command-center-groups` commands. Command center groups are promoted from the unstable API to v1: a group of signals tracked in the command center, with a primary SLO reference and related SLO references.
* Add support for resource `v1/config/MetricNameDefaultActiveSeriesLimit` and the `metric-name-default-active-series-limit` commands. It sets the default active standard and histogram time series allowed for each metric name; a `v1/config/MetricNameActiveSeriesLimit` overrides the default for its metric name.
* Add `custom_subdomain` to the `v1/config/ExternalConnection` Datadog config. It names the sub-domain of the Datadog org's web UI and affects only UI links.
* Add `USER` collection reference type to `v1/config` and `unstable/config`, for a user's personal collection. Only notebooks and dashboards can be owned by a user collection.
* Add a `matches_series` filter to listing `v1/config/DropRule` and `v1/config/RollupRule`, and a matching `--matches-series` flag to `drop-rules list` and `rollup-rules list`. Only rules whose filters would accept a series carrying the given labels are returned; currently only a single `__name__=<metric>` entry is accepted.
* Add `started_at` to `unstable/state` monitor status signal statuses, the time the signal started firing. Available to library consumers only.

### Changed
* Deprecate `series` on `unstable/state` monitor status signal statuses, and the `include_series_statuses` query parameter on the monitor status list endpoint. Available to library consumers only.
* Update field documentation across `v1/config`, `unstable/config`, and `v1/state` models; no functional changes.

### Removed
* Remove `unstable/config/CommandCenterGroup` from the generated `configunstable` client, replaced by `v1/config/CommandCenterGroup` and the `command-center-groups` commands. The unstable endpoints no longer exist in the public API. Available to library consumers only; there were never unstable `command-center-groups` commands.

## v1.35.0

### Added
* Add a `dashboards:importFromClassic` endpoint to `v1/config`, which converts classic dashboard JSON into a standard Dashboard and creates it, or updates an existing dashboard in place when `update_if_exists` is set. Available to library consumers only.
* Add a `dashboards:validate` endpoint to `unstable/config`, which validates dashboard JSON without persisting it. Available to library consumers only.
* Add support for resource `v1/config/MetricNameActiveSeriesLimit` and the `metric-name-active-series-limits` commands. A metric name active series limit caps the active time series allowed for a single metric name.
* Add `description` to `v1/config/Monitor`, an optional Markdown description rendered in the Chronosphere app.
* Add a `label_matchers` filter to listing `v1/config/Monitor`, and a matching `--label-matchers` flag to `monitors list`. Each entry is `name=value` or `name!=value`; all entries must hold for a monitor to be returned.
* Add `recurrence` to `v1/config/MutingRule`, which mutes on a repeating weekly schedule instead of continuously.
* Add `GCP_US_LOS_ANGELES` location to `v1/config/SyntheticTest`.
* Add `primary_slo_reference` and `related_slo_references` to `unstable/config/CommandCenterGroup`. Available to library consumers only.

### Removed
* Remove `unstable/config/MetricNameActiveSeriesLimit` from the generated `configunstable` client, replaced by `v1/config/MetricNameActiveSeriesLimit` and the `metric-name-active-series-limits` commands. The unstable endpoints no longer exist in the public API. Available to library consumers only.
* Rename the generated `configv1` monitor schedule model types (`ScheduleWeeklySchedule` becomes `MonitorScheduleWeeklySchedule`, `ScheduleDayTimeRange` becomes `ScheduleScheduleDayTimeRange`). Available to library consumers only. **This is a breaking change**.
* Remove `dns_server` and `dns_server_port` from the `v1/config/SyntheticTest` DNS test configuration. The API no longer accepts a custom nameserver, so drop the fields from any `synthetic-tests` YAML that sets them. **This is a breaking change**.
* Remove the `dashboards:createFromClassic` endpoint from `unstable/config`, replaced by `v1/config` `dashboards:importFromClassic`. Available to library consumers only.

## v1.34.0

### Added
* Add `PUT` and `DELETE` HTTP methods to `v1/config/SyntheticTest` HTTP test configuration.
* Add support for resource `unstable/config/QueryResourcePools` and the `query-resource-pools` commands. Query resource pools group automated metrics query sources (monitors, recording rules, SLOs, and service accounts) into pools with per-pool datapoints-read rate limits.

### Changed
* Rewrite field documentation across `v1/config/SyntheticTest` models for clarity; no functional changes.

## v1.33.0

### Added
* Add support for resource `v1/config/SyntheticTest` and the `synthetic-tests` commands. Synthetic tests are promoted from the unstable API to v1: configures HTTP, DNS, TCP, and TLS probes that run from a set of locations on a schedule, with per-type assertions, retry config, and optional alerting on failures.
* Add `DATADOG` connection type and `datadog` config to `v1/config/ExternalConnection`.
* Add a `dashboards:createFromClassic` endpoint to `unstable/config`, which converts raw classic (Grafana) dashboard JSON and creates the result as a standard Dashboard in one call.
* Add `severity` to `v1/state` rule evaluations, distinguishing hard evaluation failures from non-fatal warnings, and an `include_warnings` query parameter on the rule evaluation list endpoint. Both are available to library consumers only; the `rule-evaluations list` command does not expose them.
* Add support for resource `v1/config/CloudIntegration` and the `cloud-integrations` commands. Cloud integrations are promoted from the unstable API to v1: configures ingestion of metrics from an external provider through an external connection, with a `provider_config` object selecting what to ingest and `metric_labels` attached to ingested metrics.
* Add `slo_type` and `latency_threshold_nanos` to the `v1/config/SLO` SLI. `slo_type` records whether the SLO measures endpoint availability or latency, and `latency_threshold_nanos` is required for latency SLOs; both record intent only, and query generation is unchanged.
* Add a `name_contains` filter to listing `v1/config/Monitor`, and a matching `--name-contains` flag to `monitors list`. The filter is case-insensitive.
* Add a `collection` reference and an update-time `dry_run` flag to `unstable/config/Notebook`. Available to library consumers only.

### Changed
* Rename the generated `configv1` enum type `FilterOperator` to `PartitionFilterOperator` in `v1/config/ConsumptionConfig` partition filter conditions (enum values are unchanged). Available to library consumers only.
* Replace the `configunstable` client's `SyncPrometheus` error payload type `GooglerpcStatus` with `APIError`, and remove the generated `GooglerpcStatus` and `ProtobufAny` models. Available to library consumers only. **This is a breaking change**.

### Removed
* Remove support for resources `v1/config/LogScaleAlert` and `v1/config/LogScaleAction`, along with the `log-scale-alerts` and `log-scale-actions` commands. These endpoints no longer exist in the public API. **This is a breaking change**.
* Remove `unstable/config/SyntheticTest` from the generated `configunstable` client, replaced by `v1/config/SyntheticTest` and the `synthetic-tests` commands. The unstable endpoints no longer exist in the public API. Available to library consumers only; there were never unstable `synthetic-tests` commands. **This is a breaking change**.
* Remove `unstable/config/CloudIntegration` from the generated `configunstable` client, replaced by `v1/config/CloudIntegration` and the `cloud-integrations` commands. The unstable endpoints no longer exist in the public API. Available to library consumers only; there were never unstable `cloud-integrations` commands. **This is a breaking change**.

## v1.32.0

### Added
* Add `disable_repeat` field to `v1/config/NotificationPolicy` routes. When `true`, alerts are notified once and on state changes but are never re-sent on the repeat interval.
* Add `SENDGRID` connection type and `sendgrid` config to `v1/config/ExternalConnection`.
* Add `resolve_sustain_for_no_data` field to `v1/config/Monitor` series conditions, controlling how a firing condition resolves once its series stops returning data.
* Add `new_series_delay_secs` field to `v1/config/Monitor` conditions, suppressing alerts for a newly observed series until the delay has elapsed since the series was first seen.
* Add `CLOUDFLARE` provider type and `cloudflare` config to `unstable/config/CloudIntegration`.

## v1.31.0

### Added
* Add `TRACE_PROCESSED_BYTES`, `TRACE_PERSISTED_BYTES`, and `TRACE_ALL` resource groups to `v1/config/ConsumptionBudget`.
* Add `ALL` resource group to `v1/config/ConsumptionBudget`.

## v1.30.0

### Added
* Add `MONGODB_ATLAS` connection type and `mongodb_atlas` config to `v1/config/ExternalConnection`.
* Add `LOG_ALL` resource group to `v1/config/ConsumptionBudget`.

### Changed
* Replace the `trace_filter` field with `trace_span_filters` in `v1/config/ConsumptionConfig` partition filter conditions.

## v1.29.0

### Added
* Add `PARENT_SERVICE`, `PARENT_OPERATION`, `ROOT_SERVICE`, and `ROOT_OPERATION` group-by key types to `v1/config/TraceMetricsRule`.

### Removed
* Remove the deprecated `sku_group` field from `v1/config/ConsumptionBudget` thresholds. Use `resource_group` instead.

## v1.28.0

### Added
* Add `ROLLING_30_MINUTE_VOLUME` threshold type to `v1/config/ConsumptionBudget`.
* Add `CLOUDFLARE` connection type and `cloudflare` config to `v1/config/ExternalConnection`.
* Add `GCP_US_LOS_ANGELES` location to `unstable/config/SyntheticTest`, replacing `AWS_US_EAST_1`.
* Add `resource_group` field to `v1/config/ConsumptionBudget` thresholds as an alias of the deprecated `sku_group`. Regenerated the `configv1` swagger client/models from the updated public spec, which renames the generated enum type `ConsumptionBudgetSKUGroup` to `ConsumptionBudgetResourceGroup` (enum values are unchanged).

## v1.27.0

### Changed
* Changed the singular `routing_key` field in the VictorOps destination in `v1/config/NotificationPolicy` to be plural `routing_keys`

## v1.26.0

Added:
* Add `metric_filters` and `trace_filter` fields to `v1/config/ConsumptionConfig` partition filter conditions.
* Add `METRIC_PERSISTED_SERIES` and `METRIC_ALL` SKU groups and `CREDITS` unit to `v1/config/ConsumptionBudget`.
* Add `parse_field` rule type to `v1/config/LogControlConfig`.
* Add `grok_parser` to `v1/config/LogIngestConfig`.

Internal:
* Upgrade to Go 1.26.

## v1.25.0

Added:
* Add support for resource `v1/config/ExternalConnection`. Manages external connections for notification targets including Slack, PagerDuty, Webhook, VictorOps, and OpsGenie.
* Update `v1/config/NotificationPolicy` to allow configuration of notification routing to an external connection.

## v1.24.0

Added:
* Add `notification_template` field to `v1/config/Monitor` for customizing notification title and description.

## v1.23.0

Added:
* Add `resolve_value` field to `v1/config/Monitor` conditions. Allows configuring a different threshold for resolving an alert.

## v1.22.0

Added:
* Add `execution_mode` field to `v1/config/RecordingRule`.
* Pass the value of the `CHRONOSPHERE_ACTOR` environment variable in header `Chronosphere-Actor` header on API requests. The value is recorded as change metadata in Version History.
* Add support for resource `v1/config/LogRetentionConfig`.
* Add `SIGNAL_NOT_EXISTS` condition op to `v1/config/Monitor`. Signal no longer exists. Behavior varies by alert type: single monitor alerts trigger if all series are missing; signal-based alerts trigger if all series in the signal go missing; alert-on-every-series alerts trigger if any individual series disappears.

## v1.20.0

Added:
* Add `service` to `chronosphere_log_ingest_config` resource. This field replaces the `primary_key` field, which is deprecated. **This is a breaking change**.
* Add `ROLLING_1_DAY_VOLUME` and `ROLLING_7_DAY_VOLUME` thresholds to `chronosphere_consumption_budget` resource.

Deprecated:
* Deprecate the `primary_key` field in the `chronosphere_log_ingest_config` resource in favor of the `service` field. This field can no longer be set.

## v1.18.0

Added:
* Add `ROLLING_1_DAY_VOLUME` and `ROLLING_7_DAY_VOLUME` thresholds to `v1/config/ConsumptionBudget`.
* Update Prom label grammar to support UTF-8 label names.

## v1.17.0

Added:
* Add `skip_on_conflict` field to `v1/config/RollupRule`.
* Adds new resource for service attributes. 

## v1.16.0

* Adds new resource `v1/config/AzureMetricsIntegration`
* Adds `emit_metrics` and `replace_fields` control rule types to `chronosphere_log_control_config` resource.
* Adds `field_normalization` to `chronosphere_log_ingest_config` resource.

## v1.15.0

* Update parser resource in `v1/config/LogIngestConfig`
* Adds unstable resource `unstable/config/AzureMetricsIntegration`
* Fix ConsumptionConfig, LogAllocationConfig, LogControlConfig, and TraceBehaviorConfig kinds in scaffold command
* Adds new resource `v1/config/ConsumptionConfig` 
* Adds new resource `v1/config/ConsumptionBudget` 

## v1.14.0

Added:
* Add support for resource `v1/config/LogIngestConfig`
* Add support for TimeSlice SLOs

## v1.13.0

Added:
* Move SLOs stable public API in `v1/config/Slos`

## v1.12.0

Added:
* Adds support for pool PriorityThresholds in `v1/config/ResourcePools`
* Adds `chronoctl auth whoami` which prints the current user
* Adds `chronoctl auth logout` which logs out an authenticated chronoctl session

## v1.11.0

Added:
* Adds support for labels to `v1/config/Dashboard`
* Adds new unstable resource `unstable/config/SLO`
* add `is_root_span` to trace search span filter in entities:
  * `v1/config/TraceMetricRules`
  * `v1/config/TraceTailSamplingRules`
  * `v1/config/Dataset` trace datasets
* Adds `preview_behavior_assignments` to `v1/config/TraceBehaviorConfig` for previewing changes to trace behavior assignments

## v1.10.1

No changes

## v1.10.0

### Added
* Adds new resource `v1/config/LogScaleAction`
* Adds new resource `v1/config/LogScaleAlert`
* Adds new field `pool.allocation.fixed_values` to `v1/config/ResourcePools`
* Adds new state command `metric-usages-by-metric-name`
* Adds new state command `metric-usages-by-label-name`

## v1.9.0

### Added
* Adds new resource `v1/config/OtelMetricsIngestion`
* Adds support for logs in `v1/config/Dataset`

## v1.8.0

* New command: auth

## v1.7.0

### Added
* Adds new resource `v1/config/TraceBehaviorConfig`
* Adds new field `logging_query` to `v1/config/Monitor`
* Adds new field `group_by` to `v1/config/NotificationPolicy`

## v1.6.0

## Added
* New config: `v1/config/Datasets`
* New config: `v1/config/GcpMetricsIntegration`
* Adds support for entity namespaces

## v1.5.0

### Added
* New config: gcp-metrics-integrations

## v1.4.0

### Added
* Adds new field `graphite_label_policy` to `v1/config/RollupRule`

## v1.3.0

### Added
* Adds new field `drop_nan_value` to `v1/config/DropRule`
* Adds new metric type `DELTA_EXPONENTIAL_HISTOGRAM` to `v1/config/RollupRule`.

### Deprecated
* Unused field `label_replace` has been removed from `v1/config/RollupRule`.

## v1.2.0

### Added
- New config: trace-tail-sampling-rules

## v1.1.0

### Added
 - New config: trace-jaeger-remote-sampling-strategies.
 - New config: trace-metric-rules.
 - Support for new aggregation type, `COUNT_SAMPLES`.

### Fixed
 - Removed read-only fields from scaffold output for `resource-pools`.

### Misc
 - Upgraded participle library to v2.1.0
 - Added goreleaser support for releasing binaries

## v1.0.0

Initial release for chronoctl-core.

