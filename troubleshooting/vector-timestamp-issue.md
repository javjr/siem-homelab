# Vector Timestamp Issue: Alpine Linux Syslog

## Problem

Syslog events forwarded from Alpine Linux were rejected by Grafana Loki because their timestamps were considered too far in the future.

Loki returned an HTTP 400 response with a timestamp-related rejection.

<p align="center">
  <img src="./image/loki_errortimestamp.png" alt="logi logs" width="1300" />
</p>

## Environment

| Component | Configuration |
|---|---|
| SIEM Host | Debian 13 |
| Log Source | Alpine Linux |
| Vector Version | 0.43.0 |
| Log Storage | Grafana Loki |
| Transport | Syslog over TCP |
| Alpine IP | `192.168.20.2` |
| Vector Listener | `192.168.30.5:1514` |
| Alpine Timezone | WIB (UTC+7) |


## Investigation


**1. VERIFY LOG FORWARDING**

Wireshark captured Syslog traffic from Alpine Linux to the Debian SIEM server.
```bash
  logger -t timestamp-test "ALIPINE-TIMESTAMP-001"
```

The forwarded message contained an RFC 3164-style timestamp:

`<13>Dec 29 22:29:56 alpdrag timestamp-test: ALPINE-TIMESTAMP-001`

This format does not include an explicit year or timezone.

<p align="center">
  <img src="./image/wireshark-capt.png" alt="wireshark-capt" width="1000" />
</p>


**2. CHECK SYSTEM TIME**

The Alpine and Debian host clocks were checked and found to be approximately synchronized.

The Vector container displayed its system time in UTC, which was seven hours behind WIB.

**3. INSPECT VECTOR EVENTS**

A temporary Console sink was added to inspect events after the `normalize_logs` transform.

```yaml
  debug_console:
    type: console
    inputs:
      - normalize_logs
    target: stdout
    encoding:
      codec: json
```

The output (raw logs from Alpine Linux before being processed by syslog in Vector):
`2026-12-29T23:47:36Z`
showed that Alpine's local timestamp was interpreted as UTC, resulting in a timestamp approximately seven hours ahead of the correct UTC time.

<p align="center">
  <img src="./image/debugging.png" alt="debugging" width="1300" />
</p>


**4. IDENTIFY THE CAUSE**

The issue involved timezone interpretation of an RFC 3164 Syslog timestamp without explicit timezone information.

The resulting event timestamp was too far in the future for Loki to accept.

## Solution

A VRL transformation was added to correct timestamps from the Alpine Linux source only.

```vrl
if .source_ip == "192.168.20.2" {
  .timestamp = from_unix_timestamp!(
    to_unix_timestamp!(.timestamp) - 25200
  )
}
```

The correction subtracts 25,200 seconds (7 hours), converting the incorrectly interpreted WIB timestamp to the expected UTC timestamp.

The condition ensures that the correction only applies to the Alpine Linux source.

## Verification

After applying the transformation:

- Vector configuration validation succeeded.
- The corrected timestamp was visible in the Console sink.
  <p align="center">
    <img src="./image/debugging-1.png" alt="debugging" width="1300" />
  </p>
- Alpine Linux events were successfully ingested by Loki.
- Logs became visible in Grafana.
    <p align="center">
      <img src="./image/grafa.png" alt="debugging" width="1300" />
    </p>

## Result

The timestamp issue was resolved for the tested Alpine Linux Syslog events.

The temporary Console sink was removed after verification.

## Lessons Learned

- RFC 3164 timestamps do not explicitly contain timezone information.
- System timezone and event timestamp interpretation are different concepts.
- Vector transformations can be used to normalize event timestamps.
- Source-specific conditions help prevent unintended changes to other log sources.
- Troubleshooting should verify each stage of the log pipeline.