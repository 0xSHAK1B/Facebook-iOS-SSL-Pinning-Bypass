<div align="center">

# 🔓 Facebook iOS SSL Pinning Bypass

**Decrypt and inspect Facebook's full HTTPS traffic on a non-jailbroken iPhone or iPad — 2026 working build.**

[![Download IPA](https://img.shields.io/badge/⬇_Download_IPA_(v589.0.0.139.71)-1877F2?style=for-the-badge&logo=facebook&logoColor=white)](../../releases/latest)
[![Telegram](https://img.shields.io/badge/Telegram-26A5E4?style=for-the-badge&logo=telegram&logoColor=white)](https://t.me/MUH4MM4DSH4KIB)

![iOS](https://img.shields.io/badge/iOS_14.0+-000000?style=flat-square&logo=apple&logoColor=white)
![ARM64](https://img.shields.io/badge/arm64-blue?style=flat-square)
![Version](https://img.shields.io/badge/Facebook-v589.0.0.139.71-1877F2?style=flat-square&logo=facebook&logoColor=white)
![Updated](https://img.shields.io/badge/Updated-Regularly-brightgreen?style=flat-square)

🔓 Pinning defeated&nbsp;&nbsp;·&nbsp;&nbsp;🔐 Login capture&nbsp;&nbsp;·&nbsp;&nbsp;💬 Messenger&nbsp;&nbsp;·&nbsp;&nbsp;📱 No jailbreak

<img width="1276" height="862" alt="Facebook iOS SSL pinning bypass — HTTPS traffic intercepted in cleartext" src="https://github.com/user-attachments/assets/e6bded8b-20c5-4112-8d4e-4a96b3cfeba8" />

</div>

> [!TIP]
> **Download the patched IPA** from the **[Releases](../../releases/latest)** section — or message me on **[Telegram](https://t.me/MUH4MM4DSH4KIB)** for the newest build or another version.

---

## 📦 Build

| App | Bundle ID | Version | Arch |
|:----|:----------|:-------:|:----:|
| **Facebook for iOS** | `com.facebook.Facebook` | `589.0.0.139.71` | `arm64` |

---

## 🎯 What You Can Capture

| Surface | Exposed in cleartext |
|:--------|:---------------------|
| 🔐 **Login & auth** | `b-graph.facebook.com` / `b-api.facebook.com` auth, access tokens, 2FA |
| 🧩 **GraphQL** | `/graphql` doc-id queries — feed, profile, groups, Marketplace |
| 💬 **Messaging** | Messenger sync, MQTT realtime, thread & message endpoints |
| ▶️ **Feed & Reels** | ranking requests, story/reel media URLs |
| 🖼️ **Media & CDN** | photo/video delivery and the upload pipeline |
| 📊 **Ads & telemetry** | ad payloads, Pixel, analytics/tracking beacons |

---

## ⚙️ Requirements

**iOS 14.0+**, plus a MITM proxy — Burp Suite, mitmproxy, Reqable, or Proxypin.

| Install / signing | Notes |
|:--|:--|
| **TrollStore** | Permanent, no re-sign, no expiration (iOS 14.0 – 16.6.1 / 17.0). Best where supported. |
| **KravaSign** / paid Apple Developer cert | For newer iOS (17.1+, 18, 26) — stable, longer-lived signing. |
| **Sideloadly / AltStore** | Works, but a free Apple ID signature expires after 7 days and must be re-signed. |

---

## 🚀 Setup

1. **Download** the patched IPA from [Releases](../../releases/latest).
2. **Install** it — TrollStore, or sign with Sideloadly/AltStore and trust the profile under **Settings → General → VPN & Device Management**. *(Uninstall the official Facebook app first — signatures conflict.)*
3. **Trust your proxy CA** — install the `.crt`/`.pem` via **Settings → General → VPN & Device Management → Install Profile**, then enable it under **Settings → General → About → Certificate Trust Settings**.
4. **Set the Wi-Fi proxy** — **Settings → Wi-Fi → (network) → Configure Proxy → Manual**.
5. **Launch Facebook** — decrypted HTTPS streams into your proxy in real time.

> [!WARNING]
> You need **both** the CA installed **and** full trust enabled. Skip either and HTTPS decryption fails silently.

---

<div align="center">

## 💼 Need a Custom Bypass?

**Custom SSL pinning bypass · automated patching scripts · full reverse-engineering projects** — any iOS or Android app.

[![Request Custom Work](https://img.shields.io/badge/Message_me_on_Telegram-26A5E4?style=for-the-badge&logo=telegram&logoColor=white)](https://t.me/MUH4MM4DSH4KIB)

</div>

---

> [!NOTE]
> **Disclaimer** — For educational and security-research purposes only. Not affiliated with, endorsed by, or connected to Meta or Facebook. All trademarks belong to their respective owners. Only analyze traffic on accounts and devices you own or are authorized to test. Provided "as is", without warranty of any kind.

---

## 🔗 Related Projects

| App | Platform | Repository |
|-----|----------|------------|
| Facebook | Android | [Facebook SSL Pinning Bypass](https://github.com/0xSHAK1B/Facebook-SSL-Pinning-Bypass) |
| Instagram | iOS | [Instagram iOS SSL Pinning Bypass](https://github.com/0xSHAK1B/Instagram-iOS-SSL-Pinning-Bypass) |
| Threads | iOS | [Threads iOS SSL Pinning Bypass](https://github.com/0xSHAK1B/Threads-iOS-SSL-Pinning-Bypass) |
| Messenger | Android | [Messenger SSL Pinning Bypass](https://github.com/0xSHAK1B/Messenger-SSL-Pinning-Bypass) |
| TikTok | iOS | [TikTok iOS SSL Pinning Bypass](https://github.com/0xSHAK1B/TikTok-iOS-SSL-Pinning-Bypass) |
| X (Twitter) | Android | [Twitter SSL Pinning Bypass](https://github.com/0xSHAK1B/Twitter-SSL-Pinning-Bypass) |

---

<div align="center">

### 💖 Support This Project

Please **⭐ star the repo** — it helps others find it and keeps the builds coming.

| Currency | Address |
|:---------|:--------|
| **BTC** | `131NaAJooX2XYq5QUFmKsTuLQXcGNayYPJ` |
| **ETH** | `0xea9a566a5123c3a1b8d60f8bdd845835716668f0` |
| **USDT (TRC-20)** | `THssAZhUQEEsw15211rAaRLGRjSWXMX4PW` |

[![Telegram](https://img.shields.io/badge/@MUH4MM4DSH4KIB-26A5E4?style=for-the-badge&logo=telegram&logoColor=white)](https://t.me/MUH4MM4DSH4KIB)

</div>
