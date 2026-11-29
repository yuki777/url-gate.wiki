URL Gate is a Chrome extension that asks for Touch ID before opening the URLs you choose. This page walks through installing it, registering Touch ID for the first time, and using it day to day.

## Requirements

- Chrome 122 or later (or another Chromium-based browser)
- A Mac with Touch ID

## Install

1. Open [URL Gate in the Chrome Web Store](https://chromewebstore.google.com/detail/url-gate/kfbipknhomicdibklelfgeolopgpnohg).
2. Press "Add to Chrome", then "Add extension" in the dialog that asks for confirmation.

The options page opens by itself right after installation. To open it later, go to `chrome://extensions`, then the extension's "Details" → "Extension options".

Chrome keeps the extension up to date by itself. To run the code from the repository instead, see [Install from source](https://github.com/yuki777/url-gate#install-from-source) in the README.

## Register Touch ID

Registration creates a passkey that URL Gate uses to verify you. The dialogs below come from Chrome, macOS and your password manager, so their wording can differ with your versions and language.

**1. On the options page, press "Register Touch ID".**

<img src="https://raw.githubusercontent.com/yuki777/url-gate/main/docs/images/setup-1-register.png" width="600" alt="The options page with the Register Touch ID button">

**2. If you use 1Password, choose where to save the passkey.**

A 1Password dialog appears first. If you don't use 1Password or a similar password manager, this dialog does not appear and you can go straight to step 3.

- **Save in your Chrome profile** (choose this if you are not sure): press "Cancel" to close the 1Password dialog and continue with step 3. The passkey stays in this Chrome profile on this Mac, does not sync to other devices, and works with Touch ID even when 1Password is locked or not running.
- **Save in 1Password**: press "Continue" and save the passkey in 1Password. From then on 1Password performs the verification (whether it uses Touch ID depends on your 1Password settings), and the passkey syncs to your other devices with 1Password. Then skip to step 6.

<img src="https://raw.githubusercontent.com/yuki777/url-gate/main/docs/images/setup-2-1password.png" width="480" alt="The 1Password dialog asking whether to save a passkey">

**3. In Chrome's dialog, choose "Your Chrome profile".**

<img src="https://raw.githubusercontent.com/yuki777/url-gate/main/docs/images/setup-3-choose.png" width="440" alt="Chrome asking where to save the passkey, with Your Chrome profile highlighted">

**4. Chrome says "This passkey will only be saved on this device". Press "Continue".**

<img src="https://raw.githubusercontent.com/yuki777/url-gate/main/docs/images/setup-4-continue.png" width="440" alt="Chrome's Create a passkey dialog with the Continue button highlighted">

**5. Put your finger on Touch ID.**

<img src="https://raw.githubusercontent.com/yuki777/url-gate/main/docs/images/setup-5-touch-id.png" width="300" alt="The macOS Touch ID dialog">

**6. The options page shows "Registered."**

The line at the top changes to "Registered." and the button to "Register Touch ID again". To change where the passkey is saved, register again.

<img src="https://raw.githubusercontent.com/yuki777/url-gate/main/docs/images/setup-6-registered.png" width="600" alt="The options page after registration">

The dialogs name `url-gate.yuki777.github.io`. That is only the name the passkey is registered under. The host does not exist, and the extension never contacts it.

## Choose the URLs to protect

The protected URLs start with an example for AWS IAM Identity Center. On the options page, replace it with the URLs you want to protect, one per line, and press "Save with Touch ID". Saving requires Touch ID too. If you don't use the AWS example, delete its lines.

```
# Ask for Touch ID before opening the admin pages
example.com/admin

# Only the help page opens without Touch ID
!example.com/admin/help
```

The full syntax is in the README under [Protected URLs](https://github.com/yuki777/url-gate#protected-urls).

## Everyday use

Just use the browser as usual.

- When a tab tries to open a protected URL, it is replaced by the gate page and the Touch ID dialog appears. Once you pass Touch ID, that tab alone can open the URL for 2 minutes.
- The dialog also appears when an AI agent tries to open a protected URL. If you see a dialog you did not ask for, close it without approving. The gate page shows the URL that is about to be opened.

<img src="https://raw.githubusercontent.com/yuki777/url-gate/main/docs/images/setup-7-gate.png" width="600" alt="The gate page waiting for Touch ID">

## More

- [Protected URLs](https://github.com/yuki777/url-gate#protected-urls): how to write URLs and exceptions
- [Advanced syntax](https://github.com/yuki777/url-gate/blob/main/docs/advanced.md): also block requests from inside pages (`all:`), and the toolbar button
- [AWS IAM Identity Center example](https://github.com/yuki777/url-gate/blob/main/docs/aws-iam-identity-center.md)
- [What it does not prevent](https://github.com/yuki777/url-gate#what-it-does-not-prevent)
- [Privacy policy](https://github.com/yuki777/url-gate/blob/main/PRIVACY.md)
