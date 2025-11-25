## URL Lookup Privacy

Osprey strips out each URL's tracking parameters before sending it to any APIs.

**For example:**

- If you search for shirts on Amazon and
   visit: https://www.amazon.com/s?k=shirts&crid=3TOVSW14ZHF8V&sprefix=shirt%2Caps%2C175&ref=nb_sb_noss_1
- Osprey will only send https://amazon.com/s to any providers you have enabled.
- If the providers report that the page is safe to visit, Osprey caches the result for 7 days.
- It will also be cached if you click 'Continue anyway' or 'Always ignore this website' on a blocked website.
- As long as a URL is cached, no new network requests will be made for it.

The only data the providers receive is the stripped-down URL, your user agent, and your IP address. Use a reputable VPN or
proxy service if you're concerned about IP-related privacy. There are also extensions that mask your user agent, if
you're so inclined.

As for why Osprey needs to check complete URLs instead of just the domain, many phishing attacks use legitimate
companies such as Jotform to host their phishing campaigns. If Osprey only checked a website's domain name, it wouldn't
detect those threats. Osprey only sends your hostname to its various DNS providers, so if you're highly concerned
about URL page privacy, Osprey's DNS providers are there for you.

Check out our [Privacy Policy](https://osprey.ac/privacy) for more information about how we handle your data.