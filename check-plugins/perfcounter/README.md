# Check perfcounter


## Overview

Monitors local Windows performance counters, including wildcard instances. Alerts when a counter's weighted average over the last `--count` measurements (default: 5) violates its percentage or numeric thresholds. Recent measurements carry more weight.

**Important Notes:**

* Use the `tpl-service-perfcounter-windows` Director template once per group of counters with common thresholds. There is no default counter. For counters such as `% Free Space`, use lower bounds rather than the default upper bounds.
* Use local Performance Monitor paths in English or the host's language. Supply a full path for each counter, separated by commas or repeated `--perfcounter` arguments. Use `(*)` to check all instances, including `_Total` if present. Remote hosts are not supported.
* Counters whose name contains `%` use `--percent-warning` and `--percent-critical`. All others use `--number-warning` and `--number-critical`, both unset by default.

**Data Collection:**

Windows Performance Data Helper (PDH) takes two samples one second apart in a shared query so rate counters have a baseline. Each run contributes one formatted value per instance. SQLite keeps up to `--count` values from the last 24 hours per path and window size. Weights increase from 1 for the oldest to the number of available samples for the newest. The first measurement is evaluated immediately. `--count=1` skips SQLite.


## Fact Sheet

| Fact | Value |
|----|----|
| Check Plugin Download | <https://github.com/Linuxfabrik/monitoring-plugins/tree/main/check-plugins/perfcounter> |
| Nagios/Icinga Check Name | `check_perfcounter` |
| Check Interval Recommendation | Every minute |
| Can be called without parameters | No |
| Runs on | Windows |
| Compiled for Windows | Yes |
| Requirements | Read access to the selected counters |
| 3rd Party Python modules | `pywin32` |
| Uses State File | `$TEMP/linuxfabrik-monitoring-plugins-perfcounter.db` |


## Help

```text
usage: perfcounter [-h] [-V] [--always-ok] [--brief] [--count COUNT]
                   [--no-perfdata] [--number-critical NUMBER_CRIT]
                   [--number-warning NUMBER_WARN]
                   [--percent-critical PERCENT_CRIT]
                   [--percent-warning PERCENT_WARN] --perfcounter PERFCOUNTER
                   [--timeout TIMEOUT]

Monitors local Windows performance counters, including wildcard instances.
Alerts when a counter's weighted average over the last --count measurements
(default: 5) violates its percentage or numeric thresholds. Recent
measurements carry more weight.

optional arguments:
  -h, --help            show this help message and exit
  -V, --version         show program's version number and exit
  --always-ok           Always returns OK.
  --brief               Hide counters within thresholds. Perfdata and alerting
                        are unaffected.
  --count COUNT         Number of recent measurements to average per counter.
                        Default: 5
  --no-perfdata         Suppress the performance data section from the output.
                        The status message and the exit code are unaffected,
                        so alerting keeps working while trending data is
                        dropped.
  --number-critical NUMBER_CRIT
                        CRIT threshold for numbers. Supports Nagios ranges.
                        Default: None
  --number-warning NUMBER_WARN
                        WARN threshold for numbers. Supports Nagios ranges.
                        Default: None
  --percent-critical PERCENT_CRIT
                        CRIT threshold for percentages. Supports Nagios
                        ranges. Default: 90
  --percent-warning PERCENT_WARN
                        WARN threshold for percentages. Supports Nagios
                        ranges. Default: 80
  --perfcounter PERFCOUNTER
                        Comma-separated local counter paths. Case-insensitive.
                        Use (*) for all instances. Can be specified multiple
                        times. Example: `--perfcounter="\Processor(_Total)\%
                        Processor Time"`
  --timeout TIMEOUT     Counter collection timeout in seconds. Default: 8

Documentation:
https://linuxfabrik.github.io/monitoring-plugins/check-plugins/perfcounter/
```


## Usage Examples

```powershell
.\perfcounter.exe --perfcounter '\Processor(_Total)\% Processor Time' --count 1
```

```text
1 counter measured, 0 collection errors.
\Processor(_Total)\% Processor Time: 23.40% (1/1)|'processor_total_processor_time'=23.4%;80;90
```

```powershell
.\perfcounter.exe --perfcounter '\LogicalDisk(*)\% Free Space' --percent-warning '15:' --percent-critical '5:' --brief
.\perfcounter.exe --perfcounter '\Memory\Available MBytes' --number-warning '1024:' --number-critical '512:'
```


## States

* OK if every measurement is within its configured [Nagios ranges](https://linuxfabrik.github.io/monitoring-plugins/thresholds/).
* WARN if any warning range is violated or collection times out.
* CRIT if any critical range is violated.
* UNKNOWN for invalid arguments, missing dependencies, a failed query or an unreadable counter. When some counters still return data, CRIT and WARN take precedence over UNKNOWN.
* `--always-ok` forces OK for collection and threshold results.


## Perfdata / Metrics

| Name | Type | Description |
|----|----|----|
| `<path>` | Percentage | Weighted average for a counter with `%` in its name. |
| `<path>` | Number | Weighted average in the counter's native units for other counters. |

Each label is the lower-case path including its instance, with punctuation and spaces replaced by underscores. Put counters with identical normalized labels in separate services.


## Troubleshooting

### No matching instances

Run `typeperf -qx` on the Windows host and check the object, instance and counter names. An application may need to be running before its counters appear.

### Access denied

Check the counter under the agent's account. Grant membership in **Performance Monitor Users** if needed and restart the agent to refresh its group membership.


## Credits, License

* Authors: [Linuxfabrik GmbH, Zurich](https://www.linuxfabrik.ch)
* License: The Unlicense, see [LICENSE file](https://unlicense.org/).
