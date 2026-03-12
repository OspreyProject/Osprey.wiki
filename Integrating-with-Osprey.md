## REST APIs

We host our own proxy server at https://api.osprey.ac that forwards Osprey's lookup requests to your API.

Osprey requires your API to:
1. Support at least 20 req/sec (burst) from Osprey's proxy server
2. Support at least 840 req/min (sustained; [greedy refill](https://javadoc.io/doc/com.github.vladimir-bukhtoyarov/bucket4j-core/4.10.0/io/github/bucket4j/Refill.html#greedy-long-java.time.Duration-)) OR 300 req/min (sustained; [intervally refill](https://javadoc.io/doc/com.github.vladimir-bukhtoyarov/bucket4j-core/4.10.0/io/github/bucket4j/Refill.html#intervally-long-java.time.Duration-)) from Osprey's proxy server
2. Provide verdicts on the safety of URLs (malicious, phishing, etc.)
3. Respond synchronously over HTTPS with a JSON verdict per URL

Our proxy server takes in URLs from clients running Osprey like so using `application/json`:

```json
{"url": "https://example.com"}
```

It then hashes and caches the client's IP address, applies IP-level rate-limits, parses and validates the request, and normalizes the URL. If everything checks out, the proxy server makes a POST/GET request to your API, validates the response it receives, and sends your API's JSON response back to the client, where Osprey can parse the results.

No authentication keys are displayed, no logs are stored, and no user IP addresses are sent. Keep in mind that every request to your API comes from our VPS's IP address in New York, NY, so keep that in mind for your API's rate-limiting framework. Source code for our proxy server [can be found here](https://github.com/OspreyProject/OspreyProxy).

***

## DNS Servers

Unlike querying REST APIs, DNS queries are made by the user themselves.

Osprey requires your DNS servers to:
1. Support requests made using [DoH](https://en.wikipedia.org/wiki/DNS_over_HTTPS) (DNS over HTTPS)
2. Have no global rate limit for requests (rate limiting per IP is allowed)
3. Require either no API key (or it can be run through the proxy server)
4. Allow a URL to be passed on in the request made by the user
5. Have filtering for malicious and/or phishing websites
6. Avoid blocking links to advertisements or trackers

Osprey can handle any response format that your DNS server uses to block pages.