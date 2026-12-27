# Check about-me


## Overview

Collects and displays key system information: OS and kernel version, CPU configuration (physical, logical, and usable cores plus frequency), RAM, disk count, virtualization type, network interfaces, listening ports, services, scheduled jobs, installed software and user accounts. Optionally queries dmidecode on Linux and fetches the public IP address. Does not alert on inventory changes. On Linux, requires root or sudo.

**Important Notes:**

* Plugin execution may take up to 30 seconds, depending on the amount or type of installed software
* The `--dmidecode` option is Linux-only and requires sudo permissions
* On Windows, the check sees only the tasks and software visible to the agent. A service account may not see an administrator's scheduled tasks. Increase `--inventory-timeout` on slow hosts and keep it below the Director command timeout of 60 seconds.
* If `psutil` is not installed, some metrics (CPU frequency, network interfaces) will be unavailable

**Data Collection:**

* On Windows, uses Windows PowerShell, CIM and the registry to list enabled features, machine-wide software, selected tools on PATH, automatic services, enabled scheduled tasks and local users other than built-in accounts. Reports the installation date, GUI or Core installation, and BIOS or UEFI boot. The manufacturer and model identify common virtual machines; an unknown model is not proof of bare metal.
* On Linux, gathers hardware and OS data via `psutil` (if available), `lsblk`, `stat`, `/proc/mounts`, and various `systemctl` commands
* Optionally runs `dmidecode` (via `--dmidecode`) to retrieve BIOS, chassis, base board, processor, and system boot information
* Optionally fetches the public IP address from one or more configurable "what is my IP" services (via `--public-ip-url`)
* Lists all network interfaces with IPv4 addresses, listening TCP/UDP ports, non-default packages, non-default users, systemd services/mounts/automounts/timers, and cron jobs
* Optionally guesses Icinga Director tags for automated host classification (via `--tags`)


## Fact Sheet

| Fact | Value |
|----|----|
| Check Plugin Download                 | <https://github.com/Linuxfabrik/monitoring-plugins/tree/main/check-plugins/about-me> |
| Nagios/Icinga Check Name              | `check_about_me` |
| Check Interval Recommendation         | Every day |
| Can be called without parameters      | Yes |
| Runs on                               | Linux and Windows |
| Compiled for Windows                  | Yes |
| Requirements                          | Windows PowerShell 5.1 on Windows; root or sudo on Linux |
| 3rd Party Python modules              | `psutil` (optional) |


## Help

```text
usage: about-me [-h] [-V] [--always-ok] [--dmidecode] [--insecure]
                [--inventory-timeout INVENTORY_TIMEOUT] [--no-perfdata]
                [--no-proxy] [--proxy PROXY] [--public-ip-url PUBLIC_IP_URL]
                [--tags] [--timeout TIMEOUT]

Collects and displays key system information: OS and kernel version, CPU
configuration (physical, logical, and usable cores plus frequency), RAM, disk
count, virtualization type, network interfaces, listening ports, services,
scheduled jobs, installed software and user accounts. Optionally queries
dmidecode on Linux and fetches the public IP address. Does not alert on
inventory changes. On Linux, requires root or sudo.

optional arguments:
  -h, --help            show this help message and exit
  -V, --version         show program's version number and exit
  --always-ok           Always returns OK.
  --dmidecode           Linux only. Gather additional hardware information via
                        the `dmidecode` command, such as system components,
                        serial numbers, and BIOS revisions. Requires sudo
                        permissions.
  --insecure            This option explicitly allows insecure SSL
                        connections.
  --inventory-timeout INVENTORY_TIMEOUT
                        Windows inventory timeout in seconds. Default: 8
  --no-perfdata         Suppress the performance data section from the output.
                        The status message and the exit code are unaffected,
                        so alerting keeps working while trending data is
                        dropped.
  --no-proxy            Do not use a proxy, not even one the environment
                        names. Overrides `--proxy`.
  --proxy PROXY         Proxy to reach the target through. The scheme defaults
                        to `http` when omitted. Overrides the proxy the
                        environment names (`http_proxy`, `https_proxy`,
                        `all_proxy`) together with the exceptions it lists in
                        `no_proxy`, and is itself overridden by `--no-proxy`.
                        Without either parameter the environment applies.
                        Credentials belong into the environment variable
                        rather than here, because a command-line argument is
                        visible to every user on the host. Example:
                        `--proxy=http://proxy.example.com:3128`.
  --public-ip-url PUBLIC_IP_URL
                        One or more comma-separated URLs to "what is my ip"
                        online services for fetching the public IP address.
                        Example: `https://ip.linuxfabrik.ch,https://ipv4.icanh
                        azip.com,https://ipecho.net/plain,https://ipinfo.io/ip
                        `. Default: None
  --tags                Guess a list of tags to apply in Icinga Director
                        (Linuxfabrik Basket config).
  --timeout TIMEOUT     Network timeout in seconds. Default: 3 (seconds)

Documentation:
https://linuxfabrik.github.io/monitoring-plugins/check-plugins/about-me/
```


## Usage Examples

```powershell
.\about-me.exe --tags
```

```text
Linuxfabrik's Icinga Director Tags:
* OS - Windows Server 2022
* DNS Server (Windows)
```

```bash
./about-me --dmidecode
```

Shortened output example:

```text
server.example.com: Fedora Linux 42 (Workstation Edition) Kernel 6.16.4-200.fc42.x86_64 on Bare-Metal, Dell Inc. XPS 13 9350, Firmware: 1.20, SerNo: 12345678, Proc: Intel Core Ultra 7 258V, CPUs: 8/8/8 (phys/lcpu/onln), Current Speed: 3943 MHz, 30.9GiB/4.0GiB RAM (virtmem/max; reboot recommended), Disk nvme0n1 1.8T, UEFI boot, Display Server x11, tuned profile "throughput-performance", born 2024-03-20. About-me v2025090901

Hardware Info from `dmidecode`:
* BIOS: Dell Inc., Ver 1.13.0 (released 07/11/2025), ROM 64 MB
* SysInfo: Dell Inc. XPS 13 9350, SerNo 12345678, SKU n/a, Wake-up Type "Other",
  UUID 4c4c4544-005a-5110-804a-b8c04f593834
* Base Board: Type Motherboard Dell Inc. 0MMW13, SerNo /12345678/98765432/, Ver A01
* Chassis: Dell Inc., Type Notebook, SKU n/a, SerNo 12345678
  States: boot-up=Safe, pwr-supply=Safe, thermal=Safe, security=None
* Proc: Intel(R) Corporation, Ver Intel(R) Core(TM) Ultra 7 258V,
  Speed 4700 MHz/4800 MHz max., 8/8 Cores enabled, 8 Threads, Voltage 1.0 V
* System Boot: No errors detected

Interfaces (IPv4):
* ens10 192.0.2.6/32

Listening TCP/UDP Ports (ordered by port, proto, ip):
* 127.0.0.1:25/tcp4
* [::]:80/tcp6
* 0.0.0.0:111/tcp4
* [::]:111/tcp6
* 0.0.0.0:111/udp4
* [::]:111/udp6

Non-default Software (ordered by name):
name               ! version    ! from_repo                              ! installtime
-------------------+------------+----------------------------------------+------------------
at                 ! 3.1.20     ! baseos                                 ! 2022-12-07 07:18
bash-completion    ! 2.7        ! baseos                                 ! 2022-10-04 09:59
bzip2              ! 1.0.6      ! baseos                                 ! 2022-10-04 11:40
chrony             ! 4.2        ! baseos                                 ! 2022-12-07 07:17
yum-utils          ! 4.0.21     ! baseos                                 ! 2023-11-28 03:21
zstd               ! 1.4.4      ! appstream                              ! 2023-08-29 08:02

Non-default Users:
user        ! pw ! uid  ! gid  ! comment                   ! home_dir           ! user_shell
------------+----+------+------+---------------------------+--------------------+---------------
apache      ! x  ! 48   ! 48   ! Apache                    ! /usr/share/httpd   ! /sbin/nologin
postfix     ! x  ! 89   ! 89   !                           ! /var/spool/postfix ! /sbin/nologin
redis       ! x  ! 991  ! 986  ! Redis Database Server     ! /var/lib/redis     ! /sbin/nologin

systemctl get-default:
* multi-user.target

systemctl list-unit-files --type=service --state=enabled:
* atd.service
* auditd.service
* autovt@.service
* chronyd.service

systemctl list-unit-files --type=mount --state=static --state=generated:
* -.mount
* boot-efi.mount
* dev-hugepages.mount

systemctl list-unit-files --type=automount --state=enabled --state=static:
* proc-sys-fs-binfmt_misc.automount

systemctl list-timers:
unit                               ! activates                      ! next
-----------------------------------+--------------------------------+------------------------------
fstrim.timer                       ! fstrim.service                 ! Mon 2024-04-15 01:07:55 CEST
systemd-tmpfiles-clean.timer       ! systemd-tmpfiles-clean.service ! Thu 2024-04-11 04:35:37 CEST
unbound-anchor.timer               ! unbound-anchor.service         ! Thu 2024-04-11 00:00:00 CEST

crontab:
01 * * * * root run-parts /etc/cron.hourly
0 1 * * Sun root /usr/sbin/raid-check
```


## States

* OK for a completed inventory, regardless of its contents.
* WARN if Windows inventory collection times out.
* UNKNOWN if PowerShell fails, returns invalid data or cannot read an inventory section.
* `--always-ok` forces OK for inventory results, including collection failures.


## Perfdata / Metrics

| Name | Type | Description |
|----|----|----|
| cpu_freq | Number | Current CPU frequency in MHz. On Linux, reports the real-time value; on other platforms, usually the nominal fixed value. |
| cpu_logical | Number | Number of logical CPUs (physical cores multiplied by threads per core, i.e. Hyper-Threading). |
| cpu_physical | Number | Number of physical CPU cores. |
| cpu_usable | Number | Number of usable CPUs (may differ from total due to CPU affinity, cgroups, or processor groups). |
| disks | Number | Number of disks. |
| osversion | Number | OS version without dots, e.g. Windows `10.0.20348` becomes `10020348`. |
| ram | Bytes | Total RAM size. |


## Credits, License

* Authors: [Linuxfabrik GmbH, Zurich](https://www.linuxfabrik.ch)
* License: The Unlicense, see [LICENSE file](https://unlicense.org/).
