# HTTPS SSL

| File | Description |
| --- | --- |
| `0-world_wide_web` | Displays record type and destination of the www, lb-01, web-01 and web-02 subdomains |
| `1-haproxy_ssl_termination` | HAProxy config terminating SSL for www |
| `2-redirect_http_to_https` | HAProxy config that also redirects HTTP to HTTPS with a 301 |
