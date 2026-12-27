# Check http

## Overview

Checks the availability and response time of an HTTP or HTTPS endpoint. Alerts when the endpoint is unreachable, the response time violates a threshold or the status, headers or body differ from expectations. Supports extended reporting via `--lengthy`.

**Important Notes:**

* Use a read-only endpoint. The check sends the configured request on every run. Use HTTPS for Basic authentication and keep credentials on the concrete service, not the template.
* Only use `--show-body` for public content. The output can appear in notifications and logs. Store `--cookie-jar` in a private directory writable only by the monitoring user. Give each service its own file.
* HTTP/3 returns UNKNOWN because the transport does not implement QUIC. The check never falls back to another HTTP version on request failure.
* In Icinga Director, create a service from `tpl-service-http` per URL. For certificate expiry and hostname checks, use [cert](../cert/README.md).

**Data Collection:**

* Sends GET by default, or POST when given `--data` or `--data-file`. `--method` overrides either choice. Use `--no-body` to stop after the headers without changing the method, or `--method HEAD` to request only headers. Body assertions and size limits require a body.
* Uses `http_proxy`, `https_proxy` and `no_proxy` from the environment unless `--no-proxy` is set. Proxy URLs may include credentials. The proxy resolves the target; `--resolve` only applies to direct connections and preserves the original Host header and TLS server name. IP family and source address select the outgoing connection, including connections to a proxy.
* By default, a redirect is evaluated as a response. `follow` follows the Location header, `sticky` keeps the original hostname and `stickyport` also keeps the original port. Cookies are shared between hops and optionally across runs. The check refuses to forward a request body across origins or a client certificate to another hostname.
* Tests the final status, headers and decompressed body. Every specified expectation must pass. The body limit is 64 MiB. Time thresholds apply to the entire request including redirects; leave enough time in `--timeout` and the monitoring server's command timeout.


## Fact Sheet

| Fact | Value |
|----|----|
| Check Plugin Download | <https://github.com/Linuxfabrik/monitoring-plugins/tree/main/check-plugins/http> |
| Nagios/Icinga Check Name | `check_http` |
| Check Interval Recommendation | Every minute |
| Can be called without parameters | No (`--url` is required) |
| Runs on | Cross-platform |
| Compiled for Windows | No (runs with Python interpreter) |
| 3rd Party Python modules | `httpcore`, `httpx`, `h2` for HTTP/2 |
| Uses State File | Netscape cookie file only with `--cookie-jar` |


## Help

```text
usage: http [-h] [-V] [--accept-encoding ACCEPT_ENCODING] [--always-ok]
            [--auth-pass AUTH_PASS] [--auth-user AUTH_USER] [--cert CERT]
            [--content-type CONTENT_TYPE] [--cookie-jar COOKIE_JAR]
            [--critical CRITICAL] [--data DATA] [--data-file DATA_FILE]
            [--expect-body EXPECT_BODY]
            [--expect-body-regex EXPECT_BODY_REGEX]
            [--expect-body-regex-flags EXPECT_BODY_REGEX_FLAGS]
            [--expect-body-state {warning,critical}]
            [--expect-header EXPECT_HEADER] [--expect-status EXPECT_STATUS]
            [--header HEADER] [--http-version {1.1,2,3}] [--insecure]
            [--invert-expect-body-regex] [--key KEY] [--lengthy]
            [--max-redirs MAX_REDIRS] [--method METHOD] [--no-body]
            [--no-proxy]
            [--on-redirect {ok,warning,critical,follow,sticky,stickyport}]
            [--page-size-max PAGE_SIZE_MAX] [--page-size-min PAGE_SIZE_MIN]
            [--resolve RESOLVE] [--severity {warn,crit}] [--show-body]
            [--source-address SOURCE_ADDRESS] [--timeout TIMEOUT]
            [--tls-min {1.2,1.3}] --url URL [--use-ipv4] [--use-ipv6]
            [--user-agent USER_AGENT] [--warning WARNING]

Checks the availability and response time of an HTTP or HTTPS endpoint. Alerts
when the endpoint is unreachable, the response time violates a threshold or
the status, headers or body differ from expectations. Supports extended
reporting via --lengthy.

optional arguments:
  -h, --help            show this help message and exit
  -V, --version         show program's version number and exit
  --accept-encoding ACCEPT_ENCODING
                        Accept-Encoding request header. Default: gzip, deflate
  --always-ok           Always returns OK.
  --auth-pass AUTH_PASS
                        Password for HTTP Basic authentication.
  --auth-user AUTH_USER
                        Username for HTTP Basic authentication.
  --cert CERT           PEM client certificate file, optionally including the
                        key.
  --content-type CONTENT_TYPE
                        Content-Type request header for the supplied data.
  --cookie-jar COOKIE_JAR
                        Read and save cookies in a Netscape cookie file.
  --critical CRITICAL   Critical response time in seconds or durations.
                        Supports Nagios ranges. Example: `1m30s`
  --data DATA           Request body as UTF-8 text.
  --data-file DATA_FILE
                        Read the request body from this file instead of
                        --data.
  --expect-body EXPECT_BODY
                        Required substring in the body. Case-sensitive.
  --expect-body-regex EXPECT_BODY_REGEX
                        Required body pattern. Uses Python regular
                        expressions. Case-sensitive by default.
  --expect-body-regex-flags EXPECT_BODY_REGEX_FLAGS
                        Comma-separated flags: i (ignore case), s (dot matches
                        newlines).
  --expect-body-state {warning,critical}
                        State for failed body matches. Default: critical
  --expect-header EXPECT_HEADER
                        Required response header as "Name: regex". Uses Python
                        regular expressions. Names are case-insensitive,
                        values case-sensitive. Can be specified multiple
                        times.
  --expect-status EXPECT_STATUS
                        Comma-separated acceptable HTTP status codes. Default:
                        200 through 399
  --header HEADER       Request header as "Name: value". Can be specified
                        multiple times.
  --http-version {1.1,2,3}
                        HTTP version. HTTP/3 requires QUIC and currently
                        returns UNKNOWN. Default: 1.1
  --insecure            This option explicitly allows insecure SSL
                        connections.
  --invert-expect-body-regex
                        Require that the body pattern does not match.
  --key KEY             PEM private key file for --cert.
  --lengthy             Extended reporting.
  --max-redirs MAX_REDIRS
                        Maximum redirects to follow. Default: 5
  --method METHOD       HTTP method. Default: GET, or POST with data
  --no-body             Stop reading after the response headers.
  --no-proxy            Do not use a proxy, not even one the environment
                        names.
  --on-redirect {ok,warning,critical,follow,sticky,stickyport}
                        Report a state or follow redirects, optionally keeping
                        the original host (sticky) or host and port
                        (stickyport). Default: ok
  --page-size-max PAGE_SIZE_MAX
                        Maximum accepted response body size in bytes.
  --page-size-min PAGE_SIZE_MIN
                        Minimum accepted response body size in bytes.
  --resolve RESOLVE     Override one direct connection address as
                        host:port:addr.
  --severity {warn,crit}
                        State on network timeout. Default: warn
  --show-body           Include the response body in the output.
  --source-address SOURCE_ADDRESS
                        Local IP address for outgoing connections.
  --timeout TIMEOUT     Network timeout in seconds. Default: 3
  --tls-min {1.2,1.3}   Minimum TLS version.
  --url URL             HTTP or HTTPS URL to check.
  --use-ipv4            Connect over IPv4 only.
  --use-ipv6            Connect over IPv6 only.
  --user-agent USER_AGENT
                        User-Agent request header. Default: Linuxfabrik
                        Monitoring Plugins
  --warning WARNING     Warning response time in seconds or durations.
                        Supports Nagios ranges. Example: `5s`

Documentation:
https://linuxfabrik.github.io/monitoring-plugins/check-plugins/http/
```


## Usage Examples

```bash
./http --url https://service.example/health --expect-status 200 --expect-body ready --warning 1s --critical 2s
```

```text
HTTP/1.1 200, 0.127s, 5.0B|'time'=0.127000s;1;2;0 'dns_time'=0.002000s;;;0 'connect_time'=0.010000s;;;0 'tls_time'=0.030000s;;;0 'ttfb'=0.080000s;;;0 'transfer_time'=0.004000s;;;0 'size'=5B;;;0 'status_code'=200
```

```bash
./http --url https://service.example/ --on-redirect follow --expect-header 'Content-Type: ^text/html' --lengthy
```

```text
HTTP/1.1 200, 0.237s, 512.0B
Redirects followed: 1
DNS: 0.004s, CONNECT: 0.020s, TLS: 0.060s, TTFB: 0.140s, TRANSFER: 0.010s|'time'=0.237000s;;;0 'dns_time'=0.004000s;;;0 'connect_time'=0.020000s;;;0 'tls_time'=0.060000s;;;0 'ttfb'=0.140000s;;;0 'transfer_time'=0.010000s;;;0 'size'=512B;;;0 'status_code'=200
```


## States

* OK if the response meets all expectations and time thresholds. Defaults accept status codes 200 through 399 with no time threshold.
* WARN for a timeout, a warning time range violation, `--on-redirect warning` on a redirect, or a failed body match with `--expect-body-state warning`.
* CRIT for an unreachable endpoint, TLS failure, rejected redirect, exceeded redirect or body limit, unexpected status or header, page size outside the limits, critical time range violation or failed body match by default. Also for a timeout with `--severity crit` or a redirect with `--on-redirect critical`.
* UNKNOWN for invalid parameters, unreadable files, unsupported HTTP/3 or missing dependencies.
* The worst finding wins. `--always-ok` forces operational alerts to OK without hiding the findings.


## Perfdata / Metrics

| Name | Type | Description |
|----|----|----|
| time | Seconds | Total elapsed request time including redirects. |
| dns_time | Seconds | Time resolving connection addresses across all hops. |
| connect_time | Seconds | TCP connection time across all hops. |
| tls_time | Seconds | TLS handshake time across all hops, zero for plain HTTP. |
| ttfb | Seconds | Time from request transmission to first response byte, summed across hops. |
| transfer_time | Seconds | Time between first and last received bytes, summed across hops. |
| size | Bytes | Final decoded body size, zero when not read. |
| status_code | Number | HTTP status of the last response. |


## Troubleshooting

### `HTTP request failed (ConnectError).`

Check name resolution, port and certificate trust from the host running the check. For a proxy, inspect the environment of the monitoring daemon, not just the interactive shell. To test one backend directly without changing the TLS hostname, use `--no-proxy --resolve service.example:443:192.0.2.1`.

### `Maximum redirects exceeded.`

Check the Location chain for a loop or a login page. If the service redirects to a different host or port, use `--on-redirect follow` instead of forcing the original destination.


## Credits, License

* Authors: [Linuxfabrik GmbH, Zurich](https://www.linuxfabrik.ch)
* License: The Unlicense, see [LICENSE file](https://unlicense.org/).
