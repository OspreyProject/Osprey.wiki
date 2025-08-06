These are a few helpful resources on how to integrate your threat intelligence API feed into Osprey.

> Note: All integrations need to have a way of responding to and handling false positive reports.

## Cloud APIs

Osprey requires your API to:
1. Have no global rate limit for requests
2. Require either no API key, or a public, hard-coded API key to use
2. Support requests using either the `GET` or `POST` methods
4. Respond to the `application/json` request type
5. Accept URLs passed on through either the request URL itself, in the payload, or headers
6. Have filtering for malicious and/or phishing websites

Fundamentally, all APIs need to:
1. Allow a URL to be passed on in the request
2. Return with whether that URL should be blocked

How it happens is up to the framework of your API.

***

### Examples

Example of a request payload from Osprey:

```json
{
  "url": "https://google.com",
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

    // Checks if the URL is in the allowed cache
    if (isUrlInAllowedCache(urlObject, urlHostname, "precisionSec")) {
        console.debug(`[PrecisionSec] URL is already allowed: ${url}`);
        callback(new ProtectionResult(url, ProtectionResult.ResultType.KNOWN_SAFE, ProtectionResult.ResultOrigin.PRECISIONSEC), (new Date()).getTime() - startTime);
        return;
    }

    // Checks if the URL is in the blocked cache
    if (isUrlInBlockedCache(urlObject, urlHostname, "precisionSec")) {
        console.debug(`[PrecisionSec] URL is already blocked: ${url}`);
        callback(new ProtectionResult(url, BrowserProtection.cacheManager.getBlockedResultType(url, "precisionSec"), ProtectionResult.ResultOrigin.PRECISIONSEC), (new Date()).getTime() - startTime);
        return;
    }

    // Checks if the URL is in the processing cache
    if (isUrlInProcessingCache(urlObject, urlHostname, "precisionSec")) {
        console.debug(`[PrecisionSec] URL is already processing: ${url}`);
        callback(new ProtectionResult(url, ProtectionResult.ResultType.WAITING, ProtectionResult.ResultOrigin.PRECISIONSEC), (new Date()).getTime() - startTime);
        return;
    }

    // Adds the URL to the processing cache to prevent duplicate requests
    BrowserProtection.cacheManager.addUrlToProcessingCache(urlObject, "precisionSec", tabId);

    const apiUrl = `https://api.precisionsec.com/check_url/${encodeURIComponent(url)}`;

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
            console.warn(`[PrecisionSec] Returned early: ${response.status}`);
            callback(new ProtectionResult(url, ProtectionResult.ResultType.FAILED, ProtectionResult.ResultOrigin.PRECISIONSEC), (new Date()).getTime() - startTime);
            return;
        }

        const data = await response.json();
        const {result} = data;

        // Malicious
        if (result === "Malicious") {
            console.debug(`[PrecisionSec] Added URL to blocked cache: ${url}`);
            BrowserProtection.cacheManager.addUrlToBlockedCache(urlObject, "precisionSec", ProtectionResult.ResultType.MALICIOUS);
            callback(new ProtectionResult(url, ProtectionResult.ResultType.MALICIOUS, ProtectionResult.ResultOrigin.PRECISIONSEC), (new Date()).getTime() - startTime);
            return;
        }

        // Safe/Trusted
        if (result === "No result") {
            console.debug(`[PrecisionSec] Added URL to allowed cache: ${url}`);
            BrowserProtection.cacheManager.addUrlToAllowedCache(urlObject, "precisionSec");
            callback(new ProtectionResult(url, ProtectionResult.ResultType.ALLOWED, ProtectionResult.ResultOrigin.PRECISIONSEC), (new Date()).getTime() - startTime);
            return;
        }

        // Unexpected result
        console.warn(`[PrecisionSec] Returned an unexpected result for URL ${url}: ${data}`);
        callback(new ProtectionResult(url, ProtectionResult.ResultType.ALLOWED, ProtectionResult.ResultOrigin.PRECISIONSEC), (new Date()).getTime() - startTime);
    } catch (error) {
        console.debug(`[PrecisionSec] Failed to check URL: ${error}`);
        callback(new ProtectionResult(url, ProtectionResult.ResultType.FAILED, ProtectionResult.ResultOrigin.PRECISIONSEC), (new Date()).getTime() - startTime);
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
1. Use [Anycast technology](https://cloudflare.com/learning/cdn/glossary/anycast-network) for your servers
2. Support requests made using [DoH](https://en.wikipedia.org/wiki/DNS_over_HTTPS) (DNS over HTTPS)
3. Respond to either the `application/dns-message` or `application/dns-json` request types
4. Accept URLs passed on through either the `dns` or `name` parameters
5. Have filtering for malicious and/or phishing websites
6. Avoid blocking links to advertisements or trackers

Fundamentally, all DNS servers need to:
1. Allow a URL to be passed on in the request
2. Return with whether that URL should be blocked

How it happens is up to the framework of your DNS server.

***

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
 * Checks the URL with CleanBrowsing's Security DNS API.
 *
 * @param {Object} settings - The settings object containing user preferences.
 */
async function checkUrlWithCleanBrowsingSecurity(settings) {
    // Checks if the provider is enabled
    if (!settings.cleanBrowsingSecurityEnabled) {
        return;
    }

    // Checks if the URL is in the allowed cache
    if (isUrlInAllowedCache(urlObject, urlHostname, "cleanBrowsingSecurity")) {
        console.debug(`[CleanBrowsing Security] URL is already allowed: ${url}`);
        callback(new ProtectionResult(url, ProtectionResult.ResultType.KNOWN_SAFE, ProtectionResult.ResultOrigin.CLEANBROWSING_SECURITY), (new Date()).getTime() - startTime);
        return;
    }

    // Checks if the URL is in the blocked cache
    if (isUrlInBlockedCache(urlObject, urlHostname, "cleanBrowsingSecurity")) {
        console.debug(`[CleanBrowsing Security] URL is already blocked: ${url}`);
        callback(new ProtectionResult(url, BrowserProtection.cacheManager.getBlockedResultType(url, "cleanBrowsingSecurity"), ProtectionResult.ResultOrigin.CLEANBROWSING_SECURITY), (new Date()).getTime() - startTime);
        return;
    }

    // Checks if the URL is in the processing cache
    if (isUrlInProcessingCache(urlObject, urlHostname, "cleanBrowsingSecurity")) {
        console.debug(`[CleanBrowsing Security] URL is already processing: ${url}`);
        callback(new ProtectionResult(url, ProtectionResult.ResultType.WAITING, ProtectionResult.ResultOrigin.CLEANBROWSING_SECURITY), (new Date()).getTime() - startTime);
        return;
    }

    // Adds the URL to the processing cache to prevent duplicate requests
    BrowserProtection.cacheManager.addUrlToProcessingCache(urlObject, "cleanBrowsingSecurity", tabId);

    // Adds a small delay to prevent overwhelming the API
    // Ignored if all official partners are disabled
    if (settings.adGuardSecurityEnabled || settings.adGuardFamilyEnabled ||
        settings.alphaMountainEnabled || settings.controlDSecurityEnabled ||
        settings.controlDFamilyEnabled || settings.precisionSecEnabled) {
        await new Promise(resolve => setTimeout(resolve, 100));
    }

    const encodedQuery = encodeDnsQuery(encodeURIComponent(urlHostname));
    const filteringURL = `https://doh.cleanbrowsing.org/doh/security-filter/dns-query?dns=${encodedQuery}`;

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
            console.warn(`[CleanBrowsing Security] Returned early: ${filteringResponse.status}`);
            callback(new ProtectionResult(url, ProtectionResult.ResultType.FAILED, ProtectionResult.ResultOrigin.CLEANBROWSING_SECURITY), (new Date()).getTime() - startTime);
            return;
        }

        const filteringData = new Uint8Array(await filteringResponse.arrayBuffer());
        const nonFilteringData = await nonFilteringResponse.json();

        const filteringDataString = Array.from(filteringData).toString();
        console.debug(`[CleanBrowsing Security] Filtering Data: ${filteringDataString}`);

        // If the non-filtering domain returns NOERROR...
        if (nonFilteringData.Status === 0 &&
            nonFilteringData.Answer &&
            nonFilteringData.Answer.length > 0) {

            // CleanBrowsing's way of blocking the domain.
            if (filteringData[3] === 131) {
                console.debug(`[CleanBrowsing Security] Added URL to blocked cache: ${url}`);
                BrowserProtection.cacheManager.addUrlToBlockedCache(urlObject, "cleanBrowsingSecurity", ProtectionResult.ResultType.MALICIOUS);
                callback(new ProtectionResult(url, ProtectionResult.ResultType.MALICIOUS, ProtectionResult.ResultOrigin.CLEANBROWSING_SECURITY), (new Date()).getTime() - startTime);
                return;
            }
        }

        // Otherwise, the domain is either invalid or not blocked.
        console.debug(`[CleanBrowsing Security] Added URL to allowed cache: ${url}`);
        BrowserProtection.cacheManager.addUrlToAllowedCache(urlObject, "cleanBrowsingSecurity");
        callback(new ProtectionResult(url, ProtectionResult.ResultType.ALLOWED, ProtectionResult.ResultOrigin.CLEANBROWSING_SECURITY), (new Date()).getTime() - startTime);
    } catch (error) {
        console.debug(`[CleanBrowsing Security] Failed to check URL ${url}: ${error}`);
        callback(new ProtectionResult(url, ProtectionResult.ResultType.FAILED, ProtectionResult.ResultOrigin.CLEANBROWSING_SECURITY), (new Date()).getTime() - startTime);
    }
}
```

***

### Responses

You can convey a blocked response by either:
1. Modifying the domain's TTL
2. Modifying the domain's status code
3. If using dns-json, see the cloud API guidelines

### Response Examples

Modifying the TTL:
```js
// CERT-EE's way of blocking the domain.
if (filteringDataString.endsWith("180,0,0,9,58,128")) {
    console.debug(`[CERT-EE] Added URL to blocked cache: ${url}`);
    BrowserProtection.cacheManager.addUrlToBlockedCache(urlObject, "certEE", ProtectionResult.ResultType.MALICIOUS);
    callback(new ProtectionResult(url, ProtectionResult.ResultType.MALICIOUS, ProtectionResult.ResultOrigin.CERT_EE), (new Date()).getTime() - startTime);
    return;
}
```

Modifying the status code:
```js
// CleanBrowsing's way of blocking the domain.
if (filteringData[3] === 131) {
    console.debug(`[CleanBrowsing Security] Added URL to blocked cache: ${url}`);
    BrowserProtection.cacheManager.addUrlToBlockedCache(urlObject, "cleanBrowsingSecurity", ProtectionResult.ResultType.MALICIOUS);
    callback(new ProtectionResult(url, ProtectionResult.ResultType.MALICIOUS, ProtectionResult.ResultOrigin.CLEANBROWSING_SECURITY), (new Date()).getTime() - startTime);
    return;
}
```

Using JSON to convey a blocked page:
```js
// Cloudflare's way of blocking the domain.
if (filteringDataString.includes("EDE(16): Censored") ||
    filteringDataString.includes("\"TTL\":60,\"data\":\"0.0.0.0\"")) {
    console.debug(`[Cloudflare Security] Added URL to blocked cache: ${url}`);
    BrowserProtection.cacheManager.addUrlToBlockedCache(urlObject, "cloudflareSecurity", ProtectionResult.ResultType.MALICIOUS);
    callback(new ProtectionResult(url, ProtectionResult.ResultType.MALICIOUS, ProtectionResult.ResultOrigin.CLOUDFLARE_SECURITY), (new Date()).getTime() - startTime);
    return;
}
```