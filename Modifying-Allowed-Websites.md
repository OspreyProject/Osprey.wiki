## Clearing The List

If you accidentally clicked 'Continue anyway' or 'Temporarily allow this website' on a link and want to clear the list of allowed websites, here's how:

1. Right-click Osprey's icon in your extension toolbar.
2. Click the `Clear list of allowed websites` setting in the context menu.

## Modifying The List (Not Recommended)

If you want to modify the list directly in the extension's local storage cache, here's how:

> **Note:** This is fairly technical, and a GUI will be available in the future. Osprey automatically ignores websites that come back as safe for 24 hours, without breaking or blocking page elements. You can also permanently ignore/allow any websites from the block page. Most of this is not strictly necessary.

### Chrome/Edge
1. Open `chrome://extensions` or `edge://extensions` and turn on Developer mode.
2. Open Osprey's settings and click `service worker` under `Inspect views`.
3. Go to the `Application` tab. From there, click `Extension storage` and then `Local`.
4. Click on the `allowedCache` key, which is the cache we want to modify.
5. Right-click the white header text in the preview and click `Copy object`.

<img width="325" height="265" alt="image" src="https://github.com/user-attachments/assets/8cd7dc67-546a-457d-959d-84b96b4ad2cc" />

### Firefox
1. Open `about:addons`, click the gear, and select `Debug Add-ons`.
2. Click the `Inspect` next to Osprey and go to `Storage`.
3. Expand the `Extension Storage` field and click the `moz-extension://` result.
4. You should see the `allowedCache` key, which is the cache we want to modify.
5. Double-click the section on the right of `allowedCache` and copy the list to your clipboard.

### After Copying

1. Visit this [JSON beautifier](https://codebeautify.org/jsonviewer) and paste in your copied list.
2. Scroll down to the `"global"` section and type in the websites you want to add, one by one.
   - Each entry needs to follow this exact format: `"website.com": 0` with a comma at the end if another entry follows it.
   - The website should tell you if your JSON is valid or not by clicking the `Validate` button, so keep that in mind.
   - The list supports RegEx, so you can do `"*.website.com": 0` to ignore every page a website has.

Here's an example of valid JSON for reference:

```json
    "global": {
      "*.bit.ly": 0,
      "*.google.com": 0,
      "*.wix.com": 0,
      "gmail.com": 0
    },
```

After editing the list and ensuring it's valid JSON, double-click the section on the right of `allowedCache`, then copy and paste it back into place. **Make sure to reload the extension to save your changes.**