<div align="center">

# 🛡️ JustSayNo — The Actual "Reject All" Button

**Take back your privacy, one click at a time.**

[![Chrome Extension](https://img.shields.io/badge/Chrome-Extension-4285F4?logo=googlechrome&logoColor=white)](https://chrome.google.com/webstore)
[![Manifest V3](https://img.shields.io/badge/Manifest-V3-34A853?logo=googlechrome&logoColor=white)](https://developer.chrome.com/docs/extensions/mv3/intro/)
[![Version](https://img.shields.io/badge/version-1.1.1-blue)](https://github.com/gunjanjaswal/JustSayNo/releases)
[![Banners Supported](https://img.shields.io/badge/banners-1%2C000%2B-brightgreen)](#supported-cookie-banner-platforms)
[![License](https://img.shields.io/badge/License-MIT-success)](LICENSE)
[![Privacy](https://img.shields.io/badge/Privacy-100%25%20Local-FF5E5B)](PRIVACY_POLICY.md)
[![Author](https://img.shields.io/badge/by-Gunjan%20Jaswal-9333ea)](https://www.gunjanjaswal.me)
[![Support on Ko-fi](https://img.shields.io/badge/Ko--fi-Support-FF5E5B?logo=ko-fi&logoColor=white)](https://ko-fi.com/gunjanjaswal)

</div>

---

JustSayNo is a Chrome extension that automatically navigates and clicks **"Reject All"** or **"Necessary Only"** on cookie banners, instead of just hiding them. No more cookie banner fatigue. No more accidentally accepting tracking scripts.

**Current version: 1.1.1** — see [Changelog](#-changelog).

> **🔗 Links:** [Repository](https://github.com/gunjanjaswal/JustSayNo/) · [Report an Issue](https://github.com/gunjanjaswal/JustSayNo/issues) · [Email](mailto:hello@gunjanjaswal.me) · [☕ Support on Ko-fi](https://ko-fi.com/gunjanjaswal)

---

## ✨ Features

### Core Features
- **🎯 Automatic Rejection**: Automatically detects and clicks "Reject All" buttons on 1,000+ popular cookie banners
- **🔍 Shadow DOM Support**: Works even with complex banners hidden in shadow DOMs
- **⚙️ One-Time Setup**: Just choose your preference once: "Reject All" or "Necessary Only"
- **📊 Trust Badge**: See exactly how many times you've been protected with live statistics
- **🚩 Report Banner**: Found a banner we don't support? Report it with one click

### Viral Features
- **📈 Share Your Stats**: Generate shareable cards showing how many trackers you've blocked
- **🔥 Aggressive Mode (PRO)**: Coming soon - will block known analytics/advertising domains for extra protection
- **🤝 Community-Powered**: Filter lists are constantly updated by the community
- **🎉 Satisfying Feedback**: Green checkmark badge when a banner is successfully rejected

## 🚀 Installation

### From Source (Developer Mode)

1. **Download the Extension**
   ```bash
   git clone https://github.com/gunjanjaswal/JustSayNo.git
   cd JustSayNo
   ```

2. **Load in Chrome**
   - Open Chrome and navigate to `chrome://extensions/`
   - Enable "Developer mode" (toggle in top-right corner)
   - Click "Load unpacked"
   - Select the `JustSayNo` folder

3. **Complete Setup**
   - The onboarding page will open automatically
   - Choose your preference: "Reject All" or "Necessary Only"
   - You're all set! Browse the web freely.

### From Chrome Web Store
*Coming soon!*

## 📖 How to Use

### Basic Usage
1. **Install the extension** and complete the one-time setup
2. **Browse normally** - JustSayNo works automatically in the background
3. **Check your stats** - Click the extension icon to see how many banners you've rejected

### Advanced Features

#### Share Your Stats
1. Click the extension icon
2. Click "📊 Share My Stats"
3. Your stats are copied to clipboard and Twitter opens with a pre-filled tweet
4. Share with the world! 🌍

#### Report Unhandled Banner
1. Navigate to a page with a cookie banner that wasn't handled
2. Click the extension icon
3. Click "🚩 Report This Banner"
4. The banner info is saved and can be used to update the filter list

#### Pause on One Site
1. Open the site and click the extension icon
2. Turn on "Pause on this site"
3. JustSayNo leaves banners there alone until you turn it back off

#### Enable Aggressive Mode
1. Click the extension icon
2. Toggle "Aggressive Mode"
3. This will also block known tracking scripts even after clicking "Reject"

## 🛠️ Technical Details

### Architecture
- **Manifest V3**: Uses the latest Chrome extension architecture
- **Content Script**: Runs on all pages to detect and handle cookie banners
- **Background Service Worker**: Tracks statistics and manages notifications
- **Filter Lists**: Community-maintained CSS selectors for popular cookie banners

### Supported Cookie Banner Platforms
- OneTrust
- TrustArc
- Cookiebot
- Didomi
- Usercentrics
- Quantcast (QC CMP)
- Sourcepoint
- Osano
- Termly
- iubenda
- Evidon
- Complianz (WP)
- Cookie Notice for GDPR (WP)
- Moove GDPR (WP)
- CookieYes (CKY)
- WP Cookie Consent (CLI)
- Funding Choices (Google)
- And 40+ more...

### How It Works
1. **Detection**: Content script monitors the page for cookie banner containers
2. **Identification**: Matches banner elements against filter list selectors
3. **Action**: Clicks the appropriate "Reject" or "Necessary Only" button
4. **Verification**: Confirms banner was dismissed and updates statistics
5. **Feedback**: Shows success badge and optional notification

### Shadow DOM Support
Many modern cookie banners use Shadow DOM to isolate their content. JustSayNo can pierce through Shadow DOMs to find and click reject buttons that other extensions miss.

## 🤝 Contributing

We need your help to make JustSayNo better!

### Report New Banners
Found a cookie banner that JustSayNo doesn't handle? Use the "Report Banner" feature in the extension, or:

1. Open an issue on GitHub
2. Include the website URL
3. Include a screenshot if possible
4. We'll add support ASAP!

### Update Filter Lists
Know CSS? Help us maintain the filter lists:

1. Fork the repository
2. Edit `filters.json`
3. Add new selectors for cookie banner buttons
4. Submit a pull request

### Spread the Word
The best way to contribute is to tell your friends! Share your stats on social media and help others take back their privacy.

## 📊 Statistics

Track your privacy protection:
- **Total Rejections**: Lifetime count of rejected banners
- **Monthly Rejections**: This month's rejections
- **Days Protected**: Days since installation
- **Estimated Trackers Blocked**: Rough estimate based on rejections

## ⚙️ Settings

### User Preference
- **Reject All**: Clicks the "Reject All" button (default)
- **Necessary Only**: Clicks "Necessary Only" or "Essential Only" buttons

### Aggressive Mode (PRO)
Blocks known tracking domains including:
- Google Analytics
- Facebook Pixel
- Advertising networks
- And more...

### Notifications
Toggle whether you want to see notifications when banners are rejected.

## 🔒 Privacy

JustSayNo respects your privacy:
- ✅ No data collection
- ✅ No analytics
- ✅ No external servers
- ✅ All processing happens locally
- ✅ Open source - verify the code yourself

Reported banners are stored locally only. In a production version, these would be sent to a community server to improve the filter lists.

## 🐛 Known Issues

### The "Hydra" Problem
Cookie banners are constantly changing. New designs appear daily. This is why community reporting is crucial. If you find a banner we don't support, please report it!

### Delayed Banners
Some websites load cookie banners after a delay. JustSayNo checks periodically, but there may be a brief moment where the banner is visible.

### False Positives
Rarely, JustSayNo might click the wrong button. If this happens, please report it so we can improve the selectors.

## 📝 Roadmap

- [ ] Chrome Web Store release
- [ ] Firefox support
- [ ] Edge support
- [ ] Safari support
- [ ] Community filter list server
- [ ] Machine learning for banner detection
- [ ] Whitelist for trusted sites
- [ ] Dark mode
- [ ] Multi-language support

## 📜 Changelog

### 1.1.1 — 2026-12-28

- Fixed: on TrustArc banners the extension clicked the accept button. It now clicks Required only, and leaves the banner alone if there isn't one.
- Fixed: it no longer clicks Accept all on older cookie notices that have no reject option.

### 1.1.0 — 2026-12-22
- **Pause on this site.** New switch in the popup for sites where you want to handle the banner yourself. It takes effect right away, no reload needed.
- **"Necessary Only" now does what it says.** The setting was saved but never used. If you pick it, JustSayNo clicks the necessary/essential-only button when the banner has one, and falls back to rejecting everything when it doesn't.
- The share text now includes the Chrome Web Store link, and the popup shows the real version number.

### 1.0.5 — 2026-05-13
- **crosswordnexus.com fix** — page uses Silktide Cookie Consent v1.0.10. Banner is `.cc_banner.cc_container--open` with a single dismiss link (`.cc_btn_accept_all` carrying `data-cc-event="click:dismiss"`). Silktide is a notification-only plugin (no real consent toggle), so clicking dismiss is the cleanest fix. Added `.cc_banner-wrapper`, `.cc_banner.cc_container--open`, `.cc_container--open` to containers and `[data-cc-event*='dismiss']`, `.cc_btn.cc_btn_accept_all` to reject selectors.
- **All previously reported sites verified working** — boredpanda.com, scrippsnews.com, crosswordnexus.com, san.com, bluemountain.com all confirmed rejecting cookie banners end-to-end.

### 1.0.4 — 2026-05-13
- **boredpanda.com fix** — page renders two banners: (1) a WP-level `.cookie-message` with only an "Agree" link + a `.close-box` dismiss, and (2) a Didomi shadow-DOM banner inside `#didomi-host`. Two bugs prevented rejection: the `shadowDomHosts` list was missing `didomi-host` (so Didomi's `#didomi-notice-disagree-button` inside the shadow root was never reached), and the WP-level `.cookie-message` had no container/selector match. Added `#didomi-host` / `.didomi-host` to shadow-host list, and `.cookie-message` / `.cookie-policy` containers with `.close-box` reject mapping.

### 1.0.3 — 2026-05-13
- **Cross-origin iframe support** — Sourcepoint / OneTrust render the actual reject button inside a cross-origin iframe (e.g. `sp_message_iframe_*`). The content script runs inside that iframe but the iframe body had no matching banner container, so detection bailed out early. Now: when running inside an iframe whose URL/ancestor origin matches a known CMP host pattern (sourcepoint, privacy-mgmt, onetrust, cookiebot, didomi, quantcast, trustarc, usercentrics, funding-choices, iubenda, osano, termly, consensu), the container check is skipped and reject-button selectors run directly. Fixes **scrippsnews.com** (and other Sourcepoint sites).

### 1.0.2 — 2026-05-13
Added banner support reported by users:
- **boredpanda.com** — Didomi "Continue without agreeing" link + extra Didomi selectors.
- **scrippsnews.com** — Sourcepoint reject-all button (extra `sp_choice_type_REJECT_ALL` matchers, `[id^='sp_message_container_']` container).
- **crosswordnexus.com** — WordPress Cookie Notice / Complianz selectors (`#cn-refuse-cookie`, `.cmplz-deny`, container IDs).
- **san.com** — extended Quantcast/Sourcepoint container + reject matchers and generic `data-purpose='reject-all'`.
- **bluemountain.com** — Evidon decline selectors (`#_evidon-decline-button`, `.evidon-banner-decline-button`, `#_evidon_banner` container).

Also extended text-fallback list: "continue without accepting", "do not accept", "refuse", "do not consent", "object to all", "opt out", "disagree".

`filters.json` bumped to **1.1.0**. `manifest.json` bumped to **1.0.2**.

## 📄 License

MIT License - See LICENSE file for details

## 🙏 Acknowledgments

- Inspired by privacy-focused browser extensions like uBlock Origin
- Built with love for a more private web
- Thanks to all contributors and banner reporters!

## 📞 Support

- **GitHub Repository**: [https://github.com/gunjanjaswal/JustSayNo/](https://github.com/gunjanjaswal/JustSayNo/)
- **Report Issues**: [https://github.com/gunjanjaswal/JustSayNo/issues](https://github.com/gunjanjaswal/JustSayNo/issues)
- **Email**: [hello@gunjanjaswal.me](mailto:hello@gunjanjaswal.me)

## ☕ Support Development

If you find JustSayNo helpful, consider supporting its development:

[![Support on Ko-fi](https://img.shields.io/badge/Ko--fi-Support-FF5E5B?style=for-the-badge&logo=ko-fi&logoColor=white)](https://ko-fi.com/gunjanjaswal)

Your support helps keep the extension free and open source for everyone! 🙏

---

**Made with 🛡️ by privacy advocates, for privacy advocates.**

*"The best 'Accept All' button is the one you never have to see."*

---

Made with love, a little caffeine, and zero questionable shortcuts by [Gunjan Jaswal](https://gunjanjaswal.me)

© 2025 Gunjan Jaswal. All rights reserved.
