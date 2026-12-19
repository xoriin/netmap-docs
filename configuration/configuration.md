---
title: Configuration Reference
sidebar_position: 4
keywords:
  - configuration
  - environment variables
  - ports
  - reverse proxy
  - storage
---

# Configuration Reference

NetMap reads its settings from environment variables at startup. It also loads `.env` from the working directory and `/etc/netmap/netmap.env`. Environment variables set by Docker override values from those files, and most changes need a container restart.

Ports are listed on [Ports](../reference/ports.md), and database and data locations on [File Paths](../reference/file-paths.md).

## Required For Production

Set these before you expose NetMap to users:

- `APP_ENV=production`, which turns on the stricter startup checks
- `SECRET_KEY` and `MASTER_KEY`
- `APP_URL`, `CORS_ORIGINS` and `TRUSTED_HOSTS` for the public URL
- `AUTH_COOKIE_SECURE` and `SECURE_HSTS_ENABLED` for HTTPS
- `DATA_DIR` and `DATABASE_URL` if you don't use the defaults

## Environment Variables

| Variable | Required | Default | Accepted values | Secret | Restart | Description |
|---|---:|---|---|---:|---:|---|
| `APP_ENV` | No | `development` | string; `production` enables stricter startup checks | No | Yes | Runtime environment. |
| `APP_VERSION` | Fallback only | image `/app/VERSION` | string | No | Yes | Development/fallback version; the baked `/app/VERSION` is authoritative in release images. |
| `APP_URL` | Production recommended | empty | Absolute URL | No | Yes | Public URL for password reset links and security-sensitive redirects. |
| `APP_PORT` | No | `8080` in Dockerfile | TCP port | No | Yes | nginx listen port in the all-in-one container. |
| `DATABASE_URL` | No | `sqlite:////app/data/netmap.db` | SQLAlchemy URL | No | Yes | Main database connection. Current supported deployment uses SQLite. |
| `DATA_DIR` | No | `/app/data` | writable path | No | Yes | Persistent data directory. Startup fails if not writable. |
| `SECRET_KEY` | Yes in production unless file set | `None` | random string | Yes | Yes | JWT/session signing source and API-key HMAC input via signing secret. |
| `SECRET_KEY_FILE` | Alternative | `None` | file path | Yes | Yes | Read `SECRET_KEY` from a file. |
| `MASTER_KEY` | Yes in production unless file set | `None` | Fernet key | Yes | Yes | Encrypts stored secrets such as OIDC client secret and notification/SNMP secrets. |
| `MASTER_KEY_FILE` | Alternative | `None` | file path | Yes | Yes | Read `MASTER_KEY` from a file. |
| `CORS_ORIGINS` | No | `["http://localhost:8080","http://localhost:5173"]` | JSON-style list | No | Yes | Allowed browser origins for credentialed cross-origin API calls. |
| `TRUSTED_HOSTS` | No | `[]` | JSON-style list | No | Yes | Enables Starlette TrustedHostMiddleware when non-empty. |
| `TRUSTED_PROXY_IPS` | No | `[]` | JSON-style list | No | Yes | Used by request IP helper for forwarded headers. |
| `FORWARDED_ALLOW_IPS` | No | `127.0.0.1` | uvicorn value | No | Yes | Passed to uvicorn `--forwarded-allow-ips` by entrypoint. |
| `SECURE_HEADERS_ENABLED` | No | `true` | boolean | No | Yes | Enables security headers on API responses and on the app page itself. |
| `SECURE_HSTS_ENABLED` | No | `false` | boolean | No | Yes | Adds HSTS when secure headers are enabled. |
| `SECURE_HSTS_MAX_AGE` | No | `31536000` | integer seconds | No | Yes | HSTS max-age. |
| `SECURE_CONTENT_SECURITY_POLICY` | No | strict self policy | string | No | Yes | Content Security Policy for API responses. |
| `SECURE_APP_CONTENT_SECURITY_POLICY` | No | self policy that also allows the status page script hash and OpenStreetMap for Locations maps | string | No | Yes | Content Security Policy for the app page and its assets. A value containing `"`, `$`, `\` or braces is ignored with a startup warning. |
| `SECURE_REFERRER_POLICY` | No | `strict-origin-when-cross-origin` | string | No | Yes | Referrer-Policy header. |
| `SECURE_PERMISSIONS_POLICY` | No | `camera=(), geolocation=(), microphone=()` | string | No | Yes | Permissions-Policy header. |
| `AUTH_COOKIE_SECURE` | No | `false` | boolean | No | Yes | Marks auth cookies Secure; enable behind HTTPS. |
| `ACCESS_TOKEN_MINUTES` | No | `60` | integer minutes | No | Yes | Access-token lifetime. |
| `REFRESH_TOKEN_DAYS` | No | `7` | integer days | No | Yes | Refresh-token lifetime. |
| `AUTH_MAX_FAILED_ATTEMPTS` | No | `5` | integer | No | Yes | Per-user login lockout threshold. |
| `AUTH_LOCKOUT_MINUTES` | No | `15` | integer minutes | No | Yes | Login lockout duration. |
| `AUTH_PROGRESSIVE_DELAY_SECONDS` | No | `0.5` | float seconds | No | Yes | Delay applied during failed login handling. |
| `AUTH_IP_LOCKOUT_ENABLED` | No | `true` | boolean | No | Yes | Enables persistent source-IP login lockout controls. |
| `AUTH_IP_MAX_FAILED_ATTEMPTS` | No | `50` | integer | No | Yes | Source-IP threshold; intentionally higher than the account threshold for shared NATs. |
| `API_KEY_RATE_LIMIT_MAX_CALLS` | No | `120` | integer | No | Yes | Per-key fixed-window request limit. |
| `API_KEY_RATE_LIMIT_WINDOW_SECONDS` | No | `60` | integer seconds | No | Yes | API-key rate-limit window. |
| `API_KEY_MAX_FAILED_LOOKUPS` | No | `10` | integer | No | Yes | Invalid-key attempts from a client address before lockout. |
| `API_KEY_LOOKUP_LOCKOUT_MINUTES` | No | `15` | integer minutes | No | Yes | Invalid-key client-address lockout duration. |
| `DISCOVERY_SCAN_TIMEOUT_SECONDS` | No | `60` | integer seconds | No | Yes | Base (and floor) for the nmap process deadline; the deadline then scales with host count up to about 4 hours (raising this above 14400 also raises the cap). |
| `DISCOVERY_RATE_LIMIT_SECONDS` | No | `60` | integer seconds | No | Yes | Discovery scan rate limit. |
| `DISCOVERY_MAX_HOSTS_WITHOUT_CONFIRMATION` | No | `256` | integer | No | Yes | Host-count threshold requiring confirmation. |
| `DISCOVERY_MAX_HOSTS` | No | `4096` | integer | No | Yes | Maximum discovery hosts (default covers a /20; raise it for a wider target, which still needs confirmation past `DISCOVERY_MAX_HOSTS_WITHOUT_CONFIRMATION`). |
| `ACTIVE_NETWORK_PUBLIC_TARGETS_ENABLED` | No | `false` | boolean | No | Yes | Allows active tools to target public addresses when enabled. |
| `TOOL_RATE_LIMIT_MAX_CALLS` | No | `20` | integer | No | Yes | Tool endpoint rate limit. |
| `TOOL_RATE_LIMIT_WINDOW_SECONDS` | No | `60` | integer seconds | No | Yes | Tool rate-limit window. |
| `EVENT_RETENTION_DAYS` | No | `7` | integer >= 1 | No | Yes | General event retention. |
| `FIREWALL_LOG_RETENTION_DAYS` | No | `7` | integer >= 1 | No | Yes | Firewall event retention. |
| `SYSLOG_ENABLED` | No | `true` | boolean | No | Yes | Enables syslog service. |
| `SYSLOG_UDP_ENABLED` | No | `true` | boolean | No | Yes | Enables UDP listener. |
| `SYSLOG_TCP_ENABLED` | No | `true` | boolean | No | Yes | Enables TCP listener. |
| `SYSLOG_HOST` | No | `0.0.0.0` | bind address | No | Yes | Syslog bind host. |
| `SYSLOG_UDP_PORT` | No | `1514` | port | No | Yes | UDP syslog port. |
| `SYSLOG_TCP_PORT` | No | `1514` | port | No | Yes | TCP syslog port. |
| `SYSLOG_TLS_ENABLED` | No | `false` | boolean | No | Yes | Turns on the TLS syslog listener. It doesn't start unless `SYSLOG_TLS_CERTFILE` and `SYSLOG_TLS_KEYFILE` are set. |
| `SYSLOG_TLS_PORT` | No | `6514` | port | No | Yes | TLS syslog port setting. |
| `SYSLOG_TLS_CERTFILE` | No | `None` | path | No | Yes | TLS certificate path. |
| `SYSLOG_TLS_KEYFILE` | No | `None` | path | Yes | Yes | TLS private key path. |
| `SYSLOG_SENDER_ALLOWLIST` | No | `[]` | JSON-style list of IPs/CIDRs | No | Yes | Restricts accepted syslog senders when set. |
| `SYSLOG_MAX_LINE_BYTES` | No | `8192` | integer bytes | No | Yes | Maximum syslog message line size. |
| `SYSLOG_MAX_TCP_CONNECTIONS` | No | `50` | integer | No | Yes | TCP syslog connection cap. |
| `SYSLOG_WS_MAX_CONNECTIONS` | No | `50` | integer | No | Yes | Syslog WebSocket connection cap. |
| `NOTIFICATION_BLOCK_PRIVATE_TARGETS` | No | `false` | boolean | No | Yes | Blocks private notification targets when enabled. |
| `OIDC_ENABLED` | No | `false` | boolean | No | Yes, unless overridden in DB | Enables OIDC from environment. DB settings can override. |
| `OIDC_ISSUER` | No | empty | URL | No | Yes, unless overridden in DB | OIDC issuer. |
| `OIDC_CLIENT_ID` | No | empty | string | No | Yes, unless overridden in DB | OIDC client ID. |
| `OIDC_CLIENT_SECRET` | No | empty | string | Yes | Yes, unless overridden in DB | OIDC client secret. |
| `OIDC_CLIENT_SECRET_FILE` | No | `None` | path | Yes | Yes | File-based OIDC client secret. |
| `OIDC_REDIRECT_URL` | No | empty | URL | No | Yes, unless overridden in DB | Callback URL. |
| `OIDC_SCOPES` | No | `openid profile email` | space-separated scopes | No | Yes, unless overridden in DB | OIDC scopes. |
| `OIDC_ALLOWED_EMAIL_DOMAINS` | No | `[]` | JSON-style list | No | Yes, unless overridden in DB | Restricts email domains. |
| `OIDC_AUTO_PROVISION` | No | `false` | boolean | No | Yes, unless overridden in DB | Creates local users on first SSO login when allowed. |
| `OIDC_PROVIDER_NAME` | No | `SSO` | string | No | Yes, unless overridden in DB | UI label for the provider. |
| `OIDC_LINK_BY_EMAIL` | No | `true` | boolean | No | Yes, unless overridden in DB | Allows first-time link by verified email. |
| `OIDC_ALLOW_UNVERIFIED_EMAIL` | No | `false` | boolean | No | Yes, unless overridden in DB | Allows unverified email claims. |
| `OIDC_GROUP_CLAIM` | No | `groups` | claim name | No | Yes, unless overridden in DB | Claim used for role mapping. |
| `OIDC_ROLE_MAPPINGS` | No | empty | mapping string | No | Yes, unless overridden in DB | Group-to-role mapping input. |
| `OIDC_MANAGE_ROLES` | No | `false` | boolean | No | Yes, unless overridden in DB | Allows OIDC claims to manage roles. |
| `OIDC_DEFAULT_ROLE` | No | `Viewer` | role name | No | Yes, unless overridden in DB | Auto-provisioned default role. |
| `OIDC_ALLOW_SUPER_ADMIN` | No | `false` | boolean | No | Yes, unless overridden in DB | Allows OIDC mapping to SuperAdmin. |
| `LOG_LEVEL` | No | `info` | `debug`, `info`, `warning`, `error`, `critical` | No | Yes | uvicorn log level. |
| `APP_LOG_CAPACITY` | No | `5000` | integer, 100–100000 | No | Yes | Entries kept in memory for **Tools → Logs**. |
| `APP_LOG_LEVEL` | No | `INFO` | `DEBUG`, `INFO`, `WARNING`, `ERROR`, `CRITICAL` | No | Yes | Lowest level stored for **Tools → Logs**. Does not change the container log. |
| `APP_LOG_MAX_MESSAGE_CHARS` | No | `2000` | integer, 200–20000 | No | Yes | Longest stored message; longer messages are cut. |
| `APP_LOG_INCLUDE_ACCESS` | No | `false` | `true`, `false` | No | Yes | Also keep HTTP access lines. Busy instances fill the log quickly. |

`APP_CHANNEL` and `/app/VERSION_CHANNEL` identify dev/test channels when baked into those images. The container also reads three start-up variables. `PUID` and `PGID` set the user and group IDs NetMap runs as, so it can write to your data directory; see [Docker](../installation/docker.md). `FORWARDED_ALLOW_IPS` lists the proxy addresses whose forwarded headers are trusted, and defaults to `127.0.0.1`.

## Reverse Proxy

The headers and settings a reverse proxy needs are covered on [Reverse Proxy And HTTPS](../installation/reverse-proxy.md).
