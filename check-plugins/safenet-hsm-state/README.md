# Check safenet-hsm-state


## Overview

Checks the current state of a Gemalto SafeNet ProtectServer Network HSM via SSH by running a PSESH command on the appliance. Alerts when the HSM adapter reports a non-operational state or when the usage level exceeds the configured thresholds.

**Important Notes:**

* The HSM only offers password-based SSH logins. Prefer `--password-file` to keep the password out of the process list. The plugin passes the password to `sshpass` through its environment.
* Requires the `sshpass` command-line tool
* SafeNet ProtectServer Network HSM Installation and Configuration Guide: <https://thalesdocs.com/gphsm/ptk/5.2/docs/Network_HSM_Installation_Guide.pdf>

**Data Collection:**

* Connects to the HSM appliance via SSH using `sshpass` and executes the `hsm state` command
* Parses the HSM state output and extracts the usage level percentage


## Fact Sheet

| Fact | Value |
|----|----|
| Check Plugin Download                 | <https://github.com/Linuxfabrik/monitoring-plugins/tree/main/check-plugins/safenet-hsm-state> |
| Nagios/Icinga Check Name              | `check_safenet_hsm_state` |
| Check Interval Recommendation         | Every minute |
| Can be called without parameters      | No (`--hostname` and (`--password`, `--password-file` or `SSHPASS`) are required) |
| Runs on                               | Cross-platform |
| Compiled for Windows                  | No (runs with Python interpreter) |
| Requirements                          | command-line tool `sshpass` |


## Help

```text
usage: safenet-hsm-state [-h] [-V] [--always-ok] [-c CRIT] -H HOSTNAME
                         [--no-perfdata] [-p PASSWORD]
                         [--password-file PASSWORD_FILE]
                         [--severity {warn,crit}] [--timeout TIMEOUT]
                         [-u {admin,pseoperator}] [-w WARN]

Checks the current state of a Gemalto SafeNet ProtectServer Network HSM via
SSH by running a PSESH command on the appliance. Alerts when the HSM adapter
reports a non-operational state.

options:
  -h, --help            show this help message and exit
  -V, --version         show program's version number and exit
  --always-ok           Always returns OK.
  -c, --critical CRIT   CRIT threshold in percent. Default: >= 90
  -H, --hostname HOSTNAME
                        SafeNet HSM hostname or IP address.
  --no-perfdata         Suppress the performance data section from the output.
                        The status message and the exit code are unaffected,
                        so alerting keeps working while trending data is
                        dropped.
  -p, --password PASSWORD
                        SafeNet HSM password. Falls back to SSHPASS if neither
                        --password-file nor --password is given.
  --password-file PASSWORD_FILE
                        Path to a file holding the password, read from its
                        first line. Keeps the password out of the process
                        list, where a command-line argument is visible to
                        every user on the host. Takes precedence over
                        `--password`. Keep the file readable only by the
                        monitoring user. Example: `--password-
                        file=/etc/icinga2/secrets/storage`.
  --severity {warn,crit}
                        Severity for alerting. Default: crit
  --timeout TIMEOUT     Network timeout in seconds. Default: 3 (seconds)
  -u, --username {admin,pseoperator}
                        SafeNet HSM username. Example: `--username admin`.
                        Default: pseoperator
  -w, --warning WARN    WARN threshold in percent. Default: >= 80

Documentation:
https://linuxfabrik.github.io/monitoring-plugins/check-plugins/safenet-hsm-state/
```


## Usage Examples

```bash
./safenet-hsm-state --hostname=hsm.example.com --password=linuxfabrik
```

Output:

```text
HSM device 0: HSM in NORMAL MODE. RESPONDING to requests. Usage Level=95% [CRITICAL]
```


## States

* OK if the HSM is in normal mode and usage level is below the warning threshold.
* WARN or CRIT if usage level is above the configured thresholds (default: WARN >= 80%, CRIT >= 90%).
* WARN or CRIT (depending on `--severity`, default: CRIT) if the HSM is not in normal mode.
* WARN or CRIT (depending on `--severity`, default: CRIT) if command result is not equal to 0.
* `--always-ok` suppresses all alerts and always returns OK.


## Perfdata / Metrics

| Name | Type | Description |
|----|----|----|
| usage_percent | Percentage | HSM Usage Level |


## Troubleshooting

### `sshpass: Host public key is unknown. sshpass exits without confirming the new key.`

On the host running this check, manually connect to the HSM via SSH as the user running this check command. This will add the HSM to the list of known hosts.


## Credits, License

* Authors: [Linuxfabrik GmbH, Zurich](https://www.linuxfabrik.ch); originally written by Dominik Riva, Universitätsspital Basel/Switzerland
* License: The Unlicense, see [LICENSE file](https://unlicense.org/).
