# Privacy Policy — Spoiler Shield

**Last updated:** December 20, 2026

Spoiler Shield is a local-first browser extension designed to hide user-selected spoiler topics on YouTube, Instagram Web, Reddit, and X (Twitter). Your privacy is built into the extension from the ground up.

## 1. Data Collection

**Spoiler Shield does not collect, transmit, store externally, sell, or share any user data.**

- No personal information (name, email, address, account details) is collected.
- No browsing history, clickstream data, or usage analytics are collected.
- No third-party trackers, ads, SDKs, or external APIs are used.
- No network requests are sent by the extension.

## 2. How Content Filtering Works

To blur or hide spoilers as you browse, Spoiler Shield uses content scripts on supported websites:

- **Supported sites:** `youtube.com`, `instagram.com`, `reddit.com`, and `x.com` / `twitter.com`.
- **What is checked:** Visible post titles, captions, hashtags, alt text, links, and channel/handle names.
- **Where it happens:** Strictly in memory inside your browser on your own device. Matched or unmatched page content is never saved, logged, or sent anywhere.

All multi-language matching uses a built-in offline dictionary bundled inside the extension.

## 3. Local Storage & Permissions

Spoiler Shield requests only the **`storage`** permission to save your preferences locally on your device using `chrome.storage.local`:

- Active spoiler packs, strictness levels, and auto-expiry dates
- Custom blocked keywords, safe-phrase exclusions, and channel allow/block lists
- Selected languages, theme (`System` / `Light` / `Dark`), display mode, and site toggles
- Local counts of how many posts have been hidden

This data never leaves your browser unless you manually click **Export backup** to save a JSON file to your own computer.

## 4. Deleting Your Data

You can remove all stored data at any time by:

- Deleting individual packs, keywords, or resetting counts inside **Settings**, or
- Uninstalling the Spoiler Shield extension (which removes all its local storage automatically).

## 5. Changes to This Policy

If future versions introduce any change to how data is handled, this policy will be updated with a new date above and disclosed in the extension store listing.
