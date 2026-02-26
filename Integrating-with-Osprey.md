These are a few helpful resources on integrating your threat protection API/DNS server(s) into Osprey.

## Overview

Osprey is installed locally on the end users' browsers, and **they** make lookup requests to your API/DNS servers. Osprey does **not** utilize local threat intelligence feeds or central servers to make lookup requests, ensuring maximum privacy and up-to-date information for end users. This does mean that your API will have to be **publicly exposed**, so it's best to limit what data is available to Osprey's users.

Here's how lookups work:
1. A user visits a website that hasn't yet been cached locally
2. Osprey will send a request to your API with the URL
3. Your API responds with info about the URL (categories, threat score, etc.)
4. Osprey reads this and puts up the block page for that URL

## Architecture Diagram

Attached is a diagram of how Osprey's background architecture functions in a real-time scenario.

![Osprey Diagram](https://i.imgur.com/YbEbsCi.png)

## Cloud APIs

Osprey requires your API to:
1. Have no global rate limit for requests (rate limiting per IP is allowed)
2. Require either no API key or a public, hard-coded API key to use
3. Allow a URL to be passed on in the request made by the user
4. Have filtering for malicious and/or phishing websites

### Examples

Example of a request payload from Osprey:

```json
{
  "url": "https://example.com",
  "license": "8f636fd0-79a0-4e89-8c04-97a84235fb2c"
}
```

Example of a cloud API's integration in the codebase:

```js
/**
 * Checks the URL with PrecisionSec's API.
 *
 * @param {Object} settings - The settings object containing user preferences.
 */
async function checkUrlWithPrecisionSec(settings) {
    // Checks if the provider is enabled
    if (!settings.precisionSecEnabled) {
        return;
    }

    const origin = ProtectionResult.Origin.PRECISIONSEC;
    const shortName = ProtectionResult.ShortName[origin];
    const cacheName = ProtectionResult.CacheName[origin];

    // Checks if the URL is in the allowed cache
    if (CacheManager.isUrlInAllowedCache(urlObject, cacheName)) {
        console.debug(`[${shortName}] URL is already allowed: ${url}`);
        callback(new ProtectionResult(url, ProtectionResult.ResultType.KNOWN_SAFE, origin));
        return;
    }

    // Checks if the URL is in the blocked cache
    if (CacheManager.isUrlInBlockedCache(urlObject, cacheName)) {
        console.debug(`[${shortName}] URL is already blocked: ${url}`);
        callback(new ProtectionResult(url, CacheManager.getBlockedResultType(url, cacheName), origin));
        return;
    }

    // Checks if the URL is in the processing cache
    if (CacheManager.isUrlInProcessingCache(urlObject, cacheName)) {
        console.debug(`[${shortName}] URL is already processing: ${url}`);
        callback(new ProtectionResult(url, ProtectionResult.ResultType.WAITING, origin));
        return;
    }

    // Adds the URL to the processing cache to prevent duplicate requests
    CacheManager.addUrlToProcessingCache(urlObject, cacheName, tabId);

    const apiUrl = `https://api.precisionsec.com/check_url/${encodedURL}`;

    try {
        const response = await fetch(apiUrl, {
            method: "GET",
            headers: {
                "Content-Type": "application/json",
                "API-Key": precisionSecKey,
            },
            signal
        });

        // Return early if the response is not OK
        if (!response.ok) {
            console.warn(`[${shortName}] Returned early: ${response.status}`);
            callback(new ProtectionResult(url, ProtectionResult.ResultType.FAILED, origin));
            return;
        }

        const data = await response.json();
        const {result} = data;

        // Malicious
        if (result === "Malicious") {
            console.debug(`[${shortName}] Added URL to blocked cache: ${url}`);
            CacheManager.addUrlToBlockedCache(urlObject, cacheName, ProtectionResult.ResultType.MALICIOUS);
            callback(new ProtectionResult(url, ProtectionResult.ResultType.MALICIOUS, origin));
            return;
        }

        // Safe/Trusted
        if (result === "No result") {
            console.debug(`[${shortName}] Added URL to allowed cache: ${url}`);
            CacheManager.addUrlToAllowedCache(urlObject, cacheName);
            callback(new ProtectionResult(url, ProtectionResult.ResultType.ALLOWED, origin));
            return;
        }

        // Unexpected result
        console.warn(`[${shortName}] Returned an unexpected result for URL ${url}: ${data}`);
        callback(new ProtectionResult(url, ProtectionResult.ResultType.ALLOWED, origin));
    } catch (error) {
        console.debug(`[${shortName}] Failed to check URL: ${error}`);
        callback(new ProtectionResult(url, ProtectionResult.ResultType.FAILED, origin));
    }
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
1. Support requests made using [DoH](https://en.wikipedia.org/wiki/DNS_over_HTTPS) (DNS over HTTPS)
2. Have no global rate limit for requests (rate limiting per IP is allowed)
3. Require either no API key or a public, hard-coded API key to use
4. Allow a URL to be passed on in the request made by the user
5. Have filtering for malicious and/or phishing websites
6. Avoid blocking links to advertisements or trackers

### Examples

Example of a request payload from Osprey:

**Unencrypted**
```
name=developers.cloudflare.com
```

**Encrypted**
```
dns=AAABAAABAAAAAAAAAmVuCXdpa2lwZWRpYQNvcmcAAAEAAQ
```

Example of a cloud API's integration in the codebase:

```js
/**
 * Checks the URL with Quad9's DNS API.
 *
 * @param {Object} settings - The settings object containing user preferences.
 */
async function checkUrlWithQuad9(settings) {
    // Checks if the provider is enabled
    if (!settings.quad9Enabled) {
        return;
    }

    const origin = ProtectionResult.Origin.QUAD9;
    const shortName = ProtectionResult.ShortName[origin];
    const cacheName = ProtectionResult.CacheName[origin];

    // Checks if the URL is in the allowed cache
    if (CacheManager.isUrlInAllowedCache(urlObject, cacheName)) {
        console.debug(`[${shortName}] URL is already allowed: ${url}`);
        callback(new ProtectionResult(url, ProtectionResult.ResultType.KNOWN_SAFE, origin));
        return;
    }

    // Checks if the URL is in the blocked cache
    if (CacheManager.isUrlInBlockedCache(urlObject, cacheName)) {
        console.debug(`[${shortName}] URL is already blocked: ${url}`);
        callback(new ProtectionResult(url, CacheManager.getBlockedResultType(url, cacheName), origin));
        return;
    }

    // Checks if the URL is in the processing cache
    if (CacheManager.isUrlInProcessingCache(urlObject, cacheName)) {
        console.debug(`[${shortName}] URL is already processing: ${url}`);
        callback(new ProtectionResult(url, ProtectionResult.ResultType.WAITING, origin));
        return;
    }

    // Adds the URL to the processing cache to prevent duplicate requests
    CacheManager.addUrlToProcessingCache(urlObject, cacheName, tabId);

    const filteringURL = `https://dns.quad9.net/dns-query?dns=${encodedDNSQuery}`;

    try {
        const filteringResponse = await fetch(filteringURL, {
            method: "GET",
            headers: {
                "Accept": "application/dns-message"
            },
            signal
        });

        const nonFilteringResponse = await fetch(nonFilteringURL, {
            method: "GET",
            headers: {
                "Accept": "application/dns-json"
            },
            signal
        });

        // Returns early if one or more of the responses is not OK
        if (!filteringResponse.ok || !nonFilteringResponse.ok) {
            console.warn(`[${shortName}] Returned early: ${filteringResponse.status}`);
            callback(new ProtectionResult(url, ProtectionResult.ResultType.FAILED, origin));
            return;
        }

        // Return early if the Content-Type is not what we expect
        if (!Validate.hasValidContentType(filteringResponse, 'application/dns-message') ||
            !Validate.hasValidContentType(nonFilteringResponse, 'application/dns-json')) {
            console.warn(`[${shortName}] Unexpected Content-Type: ${filteringResponse.headers.get('Content-Type')}, ${nonFilteringResponse.headers.get('Content-Type')}`);
            callback(new ProtectionResult(urlString, ProtectionResult.ResultType.FAILED, origin));
            return;
        }

        const filteringData = new Uint8Array(await filteringResponse.arrayBuffer());
        const nonFilteringData = await nonFilteringResponse.json();
        const {Status, Answer} = nonFilteringData;

        // Returns early if the domain is offline
        if (!(Status === 0 && Answer && Answer.length > 0)) {
            console.warn(`[${shortName}] Returned early: domain offline`);
            callback(new ProtectionResult(urlString, ProtectionResult.ResultType.FAILED, origin));
            return;
        }

        // If the data matches this specific pattern, it's blocked
        if (filteringData.length >= 4 && filteringData[3] === 3) {
            console.debug(`[${shortName}] Added URL to blocked cache: ${urlString}`);
            CacheManager.addUrlToBlockedCache(urlObject, cacheName, ProtectionResult.ResultType.MALICIOUS);
            callback(new ProtectionResult(urlString, ProtectionResult.ResultType.MALICIOUS, origin));
            return;
        }

        // Otherwise, the domain is either invalid or not blocked
        console.debug(`[${shortName}] Added URL to allowed cache: ${url}`);
        CacheManager.addUrlToAllowedCache(urlObject, cacheName);
        callback(new ProtectionResult(url, ProtectionResult.ResultType.ALLOWED, origin));
    } catch (error) {
        console.debug(`[${shortName}] Failed to check URL ${url}: ${error}`);
        callback(new ProtectionResult(url, ProtectionResult.ResultType.FAILED, origin));
    }
}
```

***

### Responses

Osprey can fully parse any property of a DNS message. Whatever you do, we'll adapt!

### Response Examples

Changing the CNAME:
```js
if (answer.type === DNSMessage.RRType.CNAME && typeof answer.rdata === "string" &&
    DNSMessage.normalizeName(answer.rdata) === "landingpage.ph.rpz.switch.ch") {
    console.debug(`[${shortName}] Added URL to blocked cache: ${url}`);
    CacheManager.addUrlToBlockedCache(urlObject, cacheName, ProtectionResult.ResultType.MALICIOUS);
    callback(new ProtectionResult(url, ProtectionResult.ResultType.MALICIOUS, origin));
    return;
}
```

Modifying the status code:
```js
if (filteringData[3] === 131) {
    console.debug(`[${shortName}] Added URL to blocked cache: ${url}`);
    CacheManager.addUrlToBlockedCache(urlObject, cacheName, ProtectionResult.ResultType.MALICIOUS);
    callback(new ProtectionResult(url, ProtectionResult.ResultType.MALICIOUS, origin));
    return;
}
```

Using JSON to convey a blocked page:
```js
if (filteringDataString.includes("EDE(16): Censored") ||
    filteringDataString.includes("\"TTL\":60,\"data\":\"0.0.0.0\"")) {
    console.debug(`[${shortName}] Added URL to blocked cache: ${url}`);
    CacheManager.addUrlToBlockedCache(urlObject, cacheName, ProtectionResult.ResultType.MALICIOUS);
    callback(new ProtectionResult(url, ProtectionResult.ResultType.MALICIOUS, origin));
    return;
}
```