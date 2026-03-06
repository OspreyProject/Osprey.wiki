## REST APIs

We host our own proxy server in Frankfurt, DE that automatically rate-limits and forwards lookup requests to your API.

Osprey requires your API to:
1. Support at least 100,000 requests/min from Osprey's proxy server
2. Provide verdicts on the safety of URLs (malicious, phishing, etc.)
3. Accept URLs via a REST API and respond synchronously
4. Return responses in JSON format with a verdict per URL

Our proxy server takes in URLs like so using `application/json`:

```json
{"url": "https://example.com"}
```

It then validates each request, makes a POST/GET request to your API, validates the response, and sends it back to the user. No authentication keys are displayed, no logs are stored, and no user IP addresses are sent. Everything comes from one endpoint in Germany at https://api.osprey.ac. Source code for our proxy server [can be found here](https://github.com/OspreyProject/OspreyProxy).

***

## DNS Servers

Unlike querying REST APIs, DNS queries are made by the user themselves.

Osprey requires your DNS servers to:
1. Support requests made using [DoH](https://en.wikipedia.org/wiki/DNS_over_HTTPS) (DNS over HTTPS)
2. Have no global rate limit for requests (rate limiting per IP is allowed)
3. Require either no API key or a public, hard-coded API key to use
4. Allow a URL to be passed on in the request made by the user
5. Have filtering for malicious and/or phishing websites
6. Avoid blocking links to advertisements or trackers

Osprey can handle any response format that your DNS server uses to block pages.