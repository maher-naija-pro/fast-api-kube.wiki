# Security Headers Explanation

This table describes each security header set in the response and its purpose in enhancing security and privacy.

# Security Headers Explanation

This table describes each security header set in the response and its purpose in enhancing security and privacy.

| Header                         | Value                                                     | Description                    |
|--------------------------------|-----------------------------------------------------------|---------------------------------|
| `Sec-Fetch-Dest`               | `document`                                                | Identifies request destination. |
| `Sec-Fetch-Mode`               | `navigate`                                                | Sets request as navigation.     |
| `Sec-Fetch-Site`               | `same-origin`                                             | Restricts to same-origin.       |
| `Sec-Fetch-User`               | `?1`                                                      | Indicates user-initiated request.|
| `Cache-Control`                | `no-store`                                                | Disables caching.               |
| `X-Frame-Options`              | `DENY`                                                    | Prevents clickjacking attacks.  |
| `server`                       | `none`                                                    | Hides server information.       |
| `date`                         | `none`                                                    | Suppresses timestamp details.   |
| `last-modified`                | `none`                                                    | Suppresses modification date.   |
| `Strict-Transport-Security`    | `max-age=31536000; includeSubDomains`                     | Enforces HTTPS connections.     |
| `X-Content-Type-Options`       | `nosniff`                                                 | Disables MIME type sniffing.    |
| `X-XSS-Protection`             | `1; mode=block`                                           | Mitigates XSS attacks.          |
| `Content-Security-Policy`      | `default-src 'self'; script-src 'self'; object-src 'none'`| Restricts content sources.      |
