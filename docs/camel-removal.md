# Removing Apache Camel from damu

Camel was removed in #583. The general method, the patterns and the pitfalls shared by every RoR migration
off Camel are in the RFC [entur/ror-tasks#48](https://github.com/entur/ror-tasks/issues/48) (Entur
internal). This file keeps only what is specific to damu.

## What replaced what

| Trigger | Was | Is |
| --- | --- | --- |
| `GtfsRouteDispatcherTopic`, `Action=Export` | `direct:exportGtfs`, `direct:validateGtfs` | `GtfsRouteDispatcherConsumer` → `GtfsExportService`, `GtfsValidationService` |
| `GtfsRouteDispatcherTopic`, `Action=Aggregation` | `direct:aggregateGtfs` and three processors | `GtfsAggregationService` |
| cron 01:00 and 14:00, and at startup | `quartz://damu/refreshStopsPeriodically`, `refreshStopsAtStartup` | `StopAreaRefreshService`, `@Scheduled` and `ApplicationReadyEvent` |
| cron 03:30 | `quartz://damu/exportStopsPeriodically` | `GtfsStopExportService`, `@Scheduled` |

Attribute echo is `PubSubAttributes.echo`; the publish-only status queues are created by
`PubSubPublishTargets` where autocreate is on; MDC is `DamuMdc`.

## Wire contract

Pinned with literals in `WireContractTest`:

- topics and subscriptions `GtfsRouteDispatcherTopic`, `DamuExportGtfsStatusQueue`,
  `MardukAggregateGtfsStatusQueue`
- request attribute `Action`, values `Export` and `Aggregation`
- echoed back to marduk: `RutebankenCorrelationId`, `RutebankenProviderId`, `RutebankenOriginalProviderId`,
  `EnturDatasetReferential`; in practice the **whole** request attribute map, as Camel did
- export status `started`, `ok`, `failed` in the **body**; aggregation status the same values in the
  **`status` attribute**, with an empty body
- the aggregation request body is a comma-separated file list
- blob paths `outbound/netex/<codespace>-aggregated-netex.zip`, `<folder>/gtfs/<codespace>-aggregated-gtfs.zip`,
  `gtfsreport.entur.org/<codespace>-gtfs-validation-reports.zip`, `outbound/gtfs/rb_norway-aggregated-gtfs.zip`,
  `outbound/gtfs/rb_norway-aggregated-gtfs-basic.zip`, `tiamat/Current_latest-gtfs.zip`
- `maxDeliveryAttempts=5`, equal to `dead_letter_policy.max_delivery_attempts` on the subscription in
  marduk's `terraform/pubsub.tf`. Change them together

## Deliberate differences

- **`breadcrumbId` is no longer published.** Nothing read it.
- **`goog*` attributes are not echoed.** Streaming pull delivers `googclient_deliveryattempt`, and damu's
  subscription has a dead-letter policy, so echoing it would be rejected on publish.
- **The aggregation status body is always empty.** marduk reads only the `status` attribute.
- **Ack deadline.** Camel extended to 600 s from each checkpoint, with no overall cap; the streaming client
  extends continuously up to 60 minutes. An aggregation over an hour would now be redelivered; raise
  `spring.cloud.gcp.pubsub.subscriber.max-ack-extension-period` if that happens.
- **No in-process retry**, as before: `damu.camel.redelivery.max=0` was deployed everywhere.

## Preserved on purpose

Changing either changes what marduk records, and both are pinned by tests:

- a missing NeTEx export leaves the job with only `started`;
- a failed aggregation leaves its downloads in `gtfs.export.download.directory`.

`GtfsExportService` reproduces Camel's `multicast`: a failed validation still uploads, then the failure is
rethrown. The exporter's stream can be read only once, so it is copied to a temp file both steps read.

## Running it

- One pod (`forceReplicas: 1`), one request at a time (`executor-threads=1`,
  `max-outstanding-element-count=1`). Nothing coordinates across pods.
- `spring.task.scheduling.pool.size=2`, one thread per job, through the `taskScheduler` bean in
  `SchedulingConfig`.
- Cron keys replaced the quartz keys: `damu.netex.stop.cache.refresh.cron` and
  `damu.netex.stop.export.cron`.
- The startup stop refresh runs on `ApplicationReadyEvent`, after the consumer has subscribed. A request in
  that window fails with `IllegalStateException` and is redelivered, as under Camel.
- `DamuPipelineTestBase` empties the shared in-memory blob store before each test.

## Known gaps

- **No shutdown drain.** Camel's `damu.shutdown.timeout=25` became the library's 10 s, so jobs that used to
  finish 10 to 25 s after SIGTERM are now redelivered. Real exports take longer than both, so the practical
  cost is small; an `InFlightMessages` drain would buy back about 15 s of the 30 s grace period.
- No alert on the subscription backlog in this repo's terraform (the subscription itself is in marduk's).

## Cleanup status

Done: the Camel-era ConfigMap block and `rbac.yaml` were removed in a later release. A rollback to a Camel
version has to go through `helm rollback`, never an image-only rollback.
