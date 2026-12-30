# Capiba — Support & Help Center

**Application:** Capiba for iOS (iOS 26.0+, Bundle ID `com.hanqing.ledger`)  
**License:** Apache-2.0 Open-Source Project  
**Repository:** https://github.com/HanqingLee/capiba

## 1. Quick Start: Pair With Your Self-Hosted Server (BYOS)

Capiba for iOS is a Bring-Your-Own-Server (BYOS) client.

1. **Deploy a Capiba server:** Follow the Docker Compose quick-start guide in https://github.com/HanqingLee/capiba and expose the gateway over HTTPS (for example, via Caddy or Tailscale Serve).
2. **Generate a pairing code:** Obtain a pairing code or access token from your server setup output or admin console.
3. **Pair on iPhone:** Open Capiba, enter your server HTTPS address ending in `/app/v1` (for example, `https://your-server.example/app/v1`), paste your pairing code, and tap **Connect**.

## 2. Frequently Asked Questions

### Does Capiba require a subscription or developer account?
No. There are no central developer accounts and no in-app purchases. You host your own server and configure your preferred AI model providers (OpenAI-compatible APIs, Anthropic, Gemini, or local inference) on your own server.

### Why is Capiba not available in China Mainland?
The initial English (`en-US`) App Store release targets supported international storefronts and excludes China Mainland (`CHN`). Open-source code and self-hosting instructions remain available publicly on GitHub.

### How do I manage iPhone permissions?
Every on-device skill (Calendar, Reminders, Alarms, Contacts, Photos, Apple Health, HomeKit, Bluetooth LE, NFC, Shortcuts, and Footprint) is optional. Open **Settings -> Device Permissions & Safety** inside Capiba to toggle individual skills or pause all device skills globally, or manage access in iOS Settings.

### Is Footprint location tracking enabled by default?
No. Footprint is **OFF by default**. When turned on, raw GPS tracks stay on your iPhone, and only arrival/departure events or simplified trip summaries sync to your own server based on the switches you enable under **Settings -> Footprint & Frequent Places**.

### How do I unpair or erase all local data?
Go to **Settings -> Unpair / Switch Server** and choose **Sign Out & Erase Local Footprint and Geofences**. This deletes your local session token, cached chats, pending items, and on-device Footprint database immediately.

## 3. Troubleshooting

- **Connection failed / Invalid URL:** Ensure the URL starts with `https://`, ends with `/app/v1`, and responds `200 OK` on `GET /app/v1/health`.
- **Session expired or revoked:** Generate a fresh pairing code on your server or check **Settings -> Paired Devices**.
- **No push notifications:** Verify notification permissions in iOS Settings and confirm push credentials are configured on your self-hosted gateway.
- **Voice playback (TTS) unavailable:** Verify your server includes `ffmpeg` and an active TTS provider; chat, cards, and files remain unaffected.

## 4. Contact & Reporting

- **Bug Reports & Feature Requests:** https://github.com/HanqingLee/capiba/issues (include iOS version, build number from Settings, and repro steps; never paste tokens or private logs)
- **Private Security Reports:** https://github.com/HanqingLee/capiba/security/advisories
- **Support Email:** hanqingdyx@gmail.com (typical response time: 2–3 business days)
- **Privacy Policy:** https://hanqinglee.github.io/capiba/privacy.html
