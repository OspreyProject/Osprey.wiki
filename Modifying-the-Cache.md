If you accidentally clicked 'Continue anyway' or 'Add hostname to allowlist' on a link and want to modify it, or clear the allowlist/cache entirely, here's how.

### Chrome/Edge
1. Open `chrome://extensions` or `edge://extensions` and turn on Developer mode.
2. Open Osprey's settings and click `service worker` under `Inspect views`.
3. Go to the `Application` tab. From there, click `Extension storage` and then `Local`.
4. You should see two keys: `Settings` and `allowedCache`, which is the cache we want to modify.
5. You can delete the entire cache by right-clicking it and clicking `Delete`.
6. You can edit the values by right-clicking the values and clicking `Edit "Value"`.
   - If you decide to edit it, I recommend using a [JSON beautifier](https://jsonformatter.org/) to understand it better. It's long.
   - After editing the list, copy and paste it back into place. The cache will now be up-to-date.

### Edge
1. TBD

### Firefox
1. TBD

The reason why I don't plan on making a page to edit the cache is that the cache is *long.* Just remember that if you click 'Continue anyway' on a blocked page, the URL will be added to the cache and ignored for 24 hours. You are actively telling Osprey that it got it wrong, and that the page isn't malicious, and shouldn't be blocked anymore by continuing.