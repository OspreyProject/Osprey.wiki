Osprey has these protection API providers enabled by default:

- [Microsoft SmartScreen](https://learn.microsoft.com/en-us/windows/security/operating-system-security/virus-and-threat-protection/microsoft-defender-smartscreen)
- [Symantec Browser Protection](https://chromewebstore.google.com/detail/symantec-browser-protecti/hielpjjagjimpgppnopiibaefhfpbpfn)
- [Emsisoft Web Protection](https://emsisoft.com/en/help/1636/web-protection)
- [Bitdefender TrafficLight](https://bitdefender.com/en-us/consumer/trafficlight)
- [Norton SafeWeb](https://safeweb.norton.com)
- [TOTAL WebShield](https://dashboard.totalwebshield.com/products/totalwebshield)
- [G DATA WebProtection](https://gdata.de/help/en/consumer/FAQ/webProtectionWinFAQ)
- [Cloudflare Security DNS](https://blog.cloudflare.com/introducing-1-1-1-1-for-families/#two-flavors-1-1-1-2-no-malware-1-1-1-3-no-malware-or-adult-content)
- [Quad9 Security DNS](https://quad9.net)
- [DNS0.eu Security DNS](https://dns0.eu/zero)
- [Control D Security DNS](https://controld.com/free-dns)
- [CleanBrowsing Security DNS](https://cleanbrowsing.org/filters/#step3)
- [OpenDNS Security DNS](https://opendns.com) (version 1.1.0)
- [AdGuard Security DNS](https://adguard-dns.io/en/public-dns.html) (version 1.1.0)

After testing, this is the list of providers that will not be added:

* [Comodo Online Security Pro](https://chromewebstore.google.com/detail/online-security-pro/ffjgpapimgnmibnacmeilgjefnoofefp)
* [Malwarebytes Browser Guard](https://chromewebstore.google.com/detail/malwarebytes-browser-guar/ihcjicgdanjaechkgeegckofjjedodee)
* [Avast Online Security](https://chromewebstore.google.com/detail/avast-online-security-pri/gomekmidlodglbbmalcneegieacbdmki)
* [McAfee WebAdvisor](https://www.mcafee.com/en-us/safe-browser/mcafee-webadvisor.html)
* [AVG Online Security](https://chromewebstore.google.com/detail/avg-online-security/nbmoafcmbajniiapeidgficgifbfmjfo)
* [Avira Browser Safety](https://chromewebstore.google.com/detail/avira-browser-safety/flliilndjeohchalpbbcdekjklbdgfkk)
* [Mozo Online Security](https://chromewebstore.google.com/detail/online-security/llbcnfanfmjhpedaedhbcnpgeepdnnok)
* [Browsing Protection by F-Secure](https://microsoftedge.microsoft.com/addons/detail/browsing-protection-by-f/cpikpibllpjmpnchjajlibnmmomnnhnm)
* [360 Internet Protection](https://chromewebstore.google.com/detail/360-internet-protection/glcimepnljoholdmjchkloafkggfoijh)
* [Netcraft Extension](https://chromewebstore.google.com/detail/netcraft-extension/bmejphbfclcpmpohkggcjeibfilpamia)
* [Guardio Protection](https://chromewebstore.google.com/detail/guardio-protection-for-ch/gjfpmkejnolcfklaaddjnckanhhgegla)
* [WOT: Website Security](https://chromewebstore.google.com/detail/wot-website-security-safe/bhmmomiinigofkjcapegjjndpbikblnp)
* [WebDefender: Privacy Protection](https://chromewebstore.google.com/detail/webdefender-antivirus-pri/hlcgjogehgfjdkkdpnhnlmhnmacaemle)
* [SpyHunter Web Security](https://chromewebstore.google.com/detail/spyhunter%C2%AE-web-security/kheeipganhdcpkecibbpgggianpodhkc)
* [BrowserGuard Anti-Phishing](https://chromewebstore.google.com/detail/anti-phising-safer-browsi/jkokgpghakemlglpcdajghjjgliaamgc)
* [RemindSecure Anti-Phishing](https://chromewebstore.google.com/detail/remindsecure-anti-phishin/efgndglekfjaibjjfhinljllmfloneeh)
* [SafeToOpen Online Security](https://chromewebstore.google.com/detail/safetoopen-online-securit/ekfkopmgnijagfmjgcjkbffcnmggekec)
* [Trend Micro ID Protection](https://chromewebstore.google.com/detail/trend-micro-id-protection/imhhfjfjfhjjjgaedcanngoffjmcblgi)
* [FDev Security](https://chromewebstore.google.com/detail/fdev-security/aehklbpkgdnlphgdbjgmlinnlmonpbcn)
* [ESET Browser Privacy & Security](https://chromewebstore.google.com/detail/eset-browser-privacy-secu/oombnmpbbhbakfpfgdflaajkhicgfaam)
* [Webroot Web Threat Shield](https://chromewebstore.google.com/detail/web-threat-shield/kjeghcllfecehndceplomkocgfbklffd)
* [Kaspersky Web Protection](https://addons.mozilla.org/en-US/firefox/addon/kaspersky-protection-2021)
* [Google Safe Browsing](https://safebrowsing.google.com)
* [Cisco Umbrella DNS](https://umbrella.cisco.com)

There could be multiple reasons for this:
1. The provider doesn't have or use a public API.
2. The provider is untrustworthy or of low quality.
3. The provider's API requires an account or authentication headers.
4. The provider's API framework is otherwise incompatible.
5. The provider directly permits its usage in Osprey.
6. The provider offers a similarly effective API.

If you're thinking of asking for one of these to be added, don't bother.