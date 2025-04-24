If you're installing Osprey on a locked-down computer and want to disable certain settings or features, here's how:

## Windows (Registry Editor)
### Chrome
1. Open `chrome://extensions`, turn on `Developer mode`, and copy Osprey's extension ID.
2. Open the Registry Editor and navigate to `HKLM\SOFTWARE\Policies\Google\Chrome\3rdParty\Extensions\<extensionID>\policy`. Make sure to replace the `<extensionID> field with the ID you copied in the previous step. If this key doesn't exist, which it likely doesn't, you need to create it manually.
3. Right-click the background and click `New >` and then `DWORD (32-bit Value)`. Input the name of the key you want to add. The available keys and their descriptions can be found in the [policies.json](https://github.com/Foulest/Osprey/blob/main/src/main/policies.json) file.
4. If the key is a `boolean`, setting the `Value data` to `0` means false, and `1` means true. If the key is an `integer`, set the `Value data` to your desired number and make sure to change the `Base` to `Decimal`.
5. Reload Osprey in `chrome://extensions` to apply your changes.

### Edge
1. Open `edge://extensions`, turn on `Developer mode`, and copy Osprey's extension ID.
2. Open the Registry Editor and navigate to `HKLM\SOFTWARE\Policies\Microsoft\Edge\3rdParty\Extensions\<extensionID>\policy`. Make sure to replace the `<extensionID> field with the ID you copied in the previous step. If this key doesn't exist, which it likely doesn't, you need to create it manually.
3. Right-click the background and click `New >` and then `DWORD (32-bit Value)`. Input the name of the key you want to add. The available keys and their descriptions can be found in the [policies.json](https://github.com/Foulest/Osprey/blob/main/src/main/policies.json) file.
4. If the key is a `boolean`, setting the `Value data` to `0` means false, and `1` means true. If the key is an `integer`, set the `Value data` to your desired number and make sure to change the `Base` to `Decimal`.
5. Reload Osprey in `chrome://extensions` to apply your changes.

### Firefox
Setting policies via the Registry Editor is not allowed using Firefox.

## Windows (Group Policy)
### Chrome
...

### Edge
...

### Firefox
...

## Mac
### Chrome
...

### Edge
...

### Firefox
...

## Linux
### Chrome
...

### Edge
...

### Firefox
...