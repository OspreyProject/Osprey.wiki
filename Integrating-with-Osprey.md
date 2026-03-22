We host our own proxy server at https://api.osprey.ac that forwards Osprey's lookup requests to your endpoint. The proxy server can also automatically download, update, and query lookup requests against a local threat intelligence feed, if needed.

Our proxy server takes in URLs from clients running Osprey like so using `application/json`:

```json
{"url": "https://example.com"}
```

It then applies IP-level rate-limits, parses and validates the request, and normalizes the URL. If everything checks out, the proxy server makes a request to your endpoint, validates the response it receives, and returns a normalized `application/json` output that the Osprey client can read, which looks like this:

```json
{"result": "malicious"}
```

No authentication keys are displayed, no logs are written to disk, and no user IP addresses are sent to your endpoint. Every request to your endpoint comes from our VPS in New York, NY, so keep that in mind for your endpoint's rate-limiting framework. Source code for our proxy server [can be found here](https://github.com/OspreyProject/OspreyProxy).

## Requirements

Osprey requires your API or DNS server to:
1. Support at least 40 req/sec (peak burst) from Osprey's proxy server
2. Support at least 2,000 req/min sustained from Osprey's proxy server
3. Provide verdicts on the safety of URLs (malicious, phishing, etc.)
4. Respond synchronously over HTTPS with a verdict per URL
5. Avoid blocking links to advertisements or trackers

We support the following formats:
- `application/json`
- `dns/json`
- `dns/message`

For local filtering lists, we support the following formats:

- `text` (including hosts file format)
- `json`