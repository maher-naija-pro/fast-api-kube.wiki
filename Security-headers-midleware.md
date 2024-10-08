# Security Headers Explanation

This table describes each security header set in the response and its purpose in enhancing security and privacy.

| Header                         | Value                                                     | Purpose                                                                                   |
|--------------------------------|-----------------------------------------------------------|-------------------------------------------------------------------------------------------|
| `Sec-Fetch-Dest`               | `document`                                                | Indicates that the request is for a document, helping to inform the server about the request's destination. |
| `Sec-Fetch-Mode`               | `navigate`                                                | Specifies the request mode as navigation, providing context for secure resource fetching.  |
| `Sec-Fetch-Site`               | `same-origin`                                             | States that the request is coming from the same origin, aiding in CSRF protection.        |
| `Sec-Fetch-User`               | `?1`                                                      | Indicates the request is user-initiated, offering an additional
