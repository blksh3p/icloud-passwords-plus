# iCloud Passwords+

**A better iCloud Passwords experience for Chrome, Brave and Edge on Mac.**

Choose a saved account right where you sign in. If a site asks for your email first and your password on the next screen, iCloud Passwords+ follows along.

<p>
  <img src="docs/popup-light.png" width="300" alt="Popup with saved accounts, Use Strong Password and the generated-password safety net">
  <img src="docs/popup-dark.png" width="300" alt="The same popup in dark mode">
</p>
<p>
  <img src="docs/in-page-list.png" width="420" alt="In-page list on a sign-up form offering Use Strong Password">
  <img src="docs/verification-code.png" width="300" alt="Verification code entry">
</p>

## Everyday sign-ins

- **Find the right account.** See the username and website together in a dropdown that matches your Mac’s light or dark appearance.
- **Pick up where you left off.** Click back into a field to reopen suggestions, even when a site replaces its sign-in form.
- **Create strong passwords.** Generate a password locally and fill both password fields when you sign up.
- **Manage verification codes.** Dismiss suggestions when they get in the way. They return when you reload the page.

## Privacy and control

You can use everyday autofill without installing the AI bridge or the automatic pairing helper. The extension keeps the last password generated for each site in session memory until you quit the browser.

**Optional AI sign-in.** The bridge lets compatible tools request a login without asking you to paste your password into a chat. Once installed, it allows fills by default without asking each time. It can submit logins and fill verification codes. Software running as your user can request fills, and anything controlling the page may read filled values. Leave the bridge uninstalled if you want to approve each sign-in yourself.

**Passkeys.** Passkey support depends on your browser and macOS. This fork hasn’t changed how passkeys work.

## Build and install on Mac

This public fork of `jvallejoarguez/icloud-passwords-plus` is under review. Start with a test browser profile and a test account. You’ll need Git, Node.js 18 or later, iCloud Keychain and a browser where Apple’s iCloud Passwords extension already works.

This repository does **not** contain Apple's code. `build.mjs` downloads the official extension from the Chrome Web Store, applies the changes in [`patches/`](patches/) and [`overlay/`](overlay/), and writes the result to `dist/`. The build keeps Apple's extension ID, so macOS's built-in password helper accepts it like the store version.

```bash
git clone https://github.com/blksh3p/icloud-passwords-plus.git
cd icloud-passwords-plus
node build.mjs
```

1. Once the build succeeds, open `chrome://extensions`, `brave://extensions` or `edge://extensions` and enable **Developer mode**.
2. Remove the Web Store version of **iCloud Passwords** from the test profile. The two versions share an extension ID.
3. Choose **Load unpacked** and select the `dist` folder in your cloned repository.
4. Click the key icon in the toolbar and enter the pairing code shown on your Mac.

**Updates are manual.** Review incoming changes, run `git pull --ff-only` and then `node build.mjs` in the repository folder. Click **Reload** on the extensions page.

To switch back, remove the unpacked extension and reinstall Apple’s iCloud Passwords from the Chrome Web Store.

## Which browsers work

The extension runs in any Chromium browser. Whether passwords arrive depends on Apple's helper, which only starts for browsers it trusts:

- **macOS**: Chrome and Edge (all channels), plus any browser signed with Apple's browser passkey entitlement (`com.apple.developer.web-browser.public-key-credential`). Brave and Helium have it. Check another browser with `codesign -d --entitlements - /Applications/<Browser>.app`. A plain Chromium build is refused by macOS, and nothing in the extension can change that.
- **Windows**: needs iCloud for Windows, which registers its helper for Chrome and Edge. The Windows look and the agent bridge's Windows install have not been tested on a Windows machine yet.

The agent bridge's `install` (below) also points the other installed browsers at Apple's helper, which is registered only in Chrome's folder on macOS and only for Chrome and Edge on Windows. Firefox is not covered: use Apple's own Firefox add-on there.

## Optional local pairing button (macOS and Brave)

Manual pairing stays unchanged. For an optional **Enter code from this Mac** button, install the separate local helper explicitly (requires Xcode Command Line Tools):

```bash
node "dist/pairing/install.mjs"
```

Reload the extension. In the Brave toolbar's pairing popup, click the button and review macOS’s Accessibility request for **iCloud Passwords+ Pairing Helper**. Once granted, click the popup button again. No web page, CLI or MCP tool triggers it. The helper looks only in the system Passwords helper’s single unminimized window. If none or more than one matches, pair manually. The code is used for the current challenge and is not placed in the popup, sent to a website, copied to the clipboard, or logged. The operating system permission can be revoked in **System Settings → Privacy & Security → Accessibility**.

This is a convenience for the macOS pairing code, not for a website’s two-factor code. The optional helper is a separate per-user installation and never runs by default or on browser startup.

## AI agents (MCP and CLI)

Agents such as Claude or Codex can sign you in with your saved logins, without receiving the password in the tool response. The bridge is one dependency-free Node script inside the built extension:

```bash
node "dist/agent/icloud-passwords.mjs" install
```

That registers the bridge with every Chromium browser on the computer and prints the command to add the MCP server to each agent. Reload the extension afterwards. `uninstall` removes it.

| Tool | What it does |
| --- | --- |
| `passwords_status` | Which browsers are connected and paired. |
| `list_logins` | Usernames saved for the sign-in page that is open. |
| `fill_login` | Fills username and password into that page. `submit: true` also submits. |
| `fill_verification_code` | Fills the saved two-factor code into the code field. |

Each tool takes an optional `url` (or hostname) to pick the tab; the default is the active tab. Agents without MCP can call the same tools from a shell: `status`, `logins [url]`, `fill [url] [--username <name>] [--submit]`, `code [url]`.

How requests work

- The password goes from Apple's helper to the extension to the page, the same path as clicking a row in the popup. It is never sent to the bridge or the agent; replies carry usernames only.
- The site is the tab's real address, not one the agent supplies, so a login is only filled on the site it was saved for.
- The bridge is a native-messaging host that only this extension can start. Its socket lives in `~/.icloud-passwords-plus` (owner-only) and every request needs a token stored there.
- **Settings → Let AI Agents Fill Logins** turns it off (on by default once the bridge is installed), shows whether the bridge is connected, and lists the last 20 fills. A filled tab gets an **AI** badge on the toolbar icon.
- Pairing and Touch ID / Windows Hello still happen as usual. An unpaired browser answers `needs_pairing` and opens the popup for the code.

Limits: anything running as your user can ask for a fill, and whoever drives the page afterwards can read what was filled into it, as with any autofill. The tools act on pages that are already open; they don't open them.

## How it works

The extension talks to macOS's `PasswordManagerBrowserExtensionHelper` through Chrome native messaging. Each browser session is unlocked with a 6-digit code (an SRP key exchange). A content script classifies forms, shows the in-page list in an extension iframe, and saves credentials when a form is submitted.

The build pins Prettier 3.3.3 to format Apple's minified sources so the patch applies with readable context. It also replaces `page_popup.html` and `style.css`, adds the agent bridge under `agent/`, adds the new strings for English and Spanish, and renames the extension to "iCloud Passwords+".

## License

The build script, patch, overlay files and screenshots are under the [MIT License](LICENSE). Apple's extension is downloaded from the Chrome Web Store at build time and stays under Apple's terms.

Not affiliated with or endorsed by Apple Inc. iCloud and iCloud Keychain are trademarks of Apple Inc.
