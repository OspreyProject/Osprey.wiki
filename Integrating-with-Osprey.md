These are a few helpful resources on how to integrate your threat intelligence API feed into Osprey.

## Cloud APIs

Osprey requires your API to:
1. Have no global rate limit for requests
2. Require no API key or a public, hard-coded API key to use
2. Support requests using either the `GET` or `POST` methods
4. Respond to the `application/json` request type
5. Accept URLs passed on through either the request URL itself, in the payload, or headers
6. Have filtering for malicious and/or phishing websites

Example of a request payload from Osprey:

```json
{
  "url": "https://google.com",
  "license": "8f636fd0-79a0-4e89-8c04-97a84235fb2c"
}
```

***

### Blocked Responses

Ideal responses must include either:
* The website classification in Strings **(Recommended)**
```json
"result": "Malicious"
```
* The website classification in Integers
```json
"categories": [9,34,35]
```
* The website classification in Booleans
```json
"malicious": true
```

***

### Allowed Responses

Ideal responses must include either:
* The website classification in Strings **(Recommended)**
```json
"result": "Allowed"
```
* The website classification in Integers
```json
"categories": []
```
* The website classification in Booleans
```json
"malicious": false
```

***

## DNS Servers

Osprey requires your DNS servers to:
1. Use [Anycast technology](https://cloudflare.com/learning/cdn/glossary/anycast-network) for your servers
2. Support requests made using [DoH](https://en.wikipedia.org/wiki/DNS_over_HTTPS) (DNS over HTTPS)
3. Respond to either the `application/dns-message` or `application/dns-json` request types
4. Accept URLs passed on through either the `dns` or `name` parameters
5. Have filtering for malicious and/or phishing websites
6. Avoid blocking links to advertisements or trackers

You can convey a blocked response by either:
1. Setting the TTL to zero
2. Differentiating the status code
3. If using dns-json, see the cloud API guidelines