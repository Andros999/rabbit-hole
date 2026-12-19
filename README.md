![Rabbit Hole — a white pixel-art rabbit diving into neon rings beside a terminal prompt](assets/dracula-pixel.png)

# Rabbit Hole

[Open @RabbitHoleConnectBot](https://t.me/RabbitHoleConnectBot) · Payments are disabled.

[Нет Telegram или звёзд? Инструкция на русском](START-RU.md)

Rabbit Hole is a planned Telegram VPN service for travelers using shared Wi-Fi in hotels, cafés and airports. This repository describes a 20-person pilot. It contains the design and artwork only. No software or checkout is live here.

## A trip through the rabbit hole

![Choose a pass, pay with Telegram Stars, import your private link, then connect](assets/journey.png)

After signing in to the venue’s Wi-Fi portal, open the bot in a private chat. Choose a pass and confirm the Stars invoice. Once the payment clears and access is ready, import your subscription link into a compatible VPN app. On another device, scan the QR code instead. Keep both private. Anyone who copies them may be able to use your pass.

## Choose your device

| Device | Recommended client | Installation |
| --- | --- | --- |
| iPhone / iPad | RabbitHole – VPN client | [App Store](https://apps.apple.com/app/id6683309629) |
| Android | Happ | [Google Play](https://play.google.com/store/apps/details?id=com.happproxy) |
| Windows | Happ | [Desktop releases](https://github.com/Happ-proxy/happ-desktop/releases/latest) · choose the Windows installer |
| macOS | Happ | [Desktop releases](https://github.com/Happ-proxy/happ-desktop/releases/latest) · choose the universal DMG |
| Linux | Happ | [Desktop releases](https://github.com/Happ-proxy/happ-desktop/releases/latest) · choose your distribution |

Both clients are independent third-party apps. Our service shares its name with the iOS client and has no affiliation with its developer. Availability varies by region. These are planned instructions pending end-to-end testing.

1. Copy your personal subscription URL from the bot.
2. In RabbitHole, add a configuration from the clipboard or link. In Happ, add a subscription from the clipboard.
3. Choose a server and connect. Approve the system VPN prompt if asked.
4. For shared Wi-Fi, check that the client routes all traffic through the tunnel. If the server list is empty, refresh the subscription and contact support before buying another pass.

## Proposed passes

| Pass | Validity | Total data | Telegram Stars |
| --- | ---: | ---: | ---: |
| White Rabbit | 7 days | 25 GB | 99 ⭐ |
| Tea Party | 30 days | 100 GB | 299 ⭐ |
| Looking Glass | 30 days | 250 GB | 449 ⭐ |
| Cheshire Cat | 90 days | 300 GB | 799 ⭐ |
| Wonderland | 180 days | 600 GB | 1,499 ⭐ |

**Each pass covers one device for one person.** The clock starts when access is ready. Uploads and downloads count toward one allowance across all locations. Access ends when time or data runs out. Renewals are manual during the pilot.

## What the tunnel protects

With full tunneling enabled, the VPN encrypts routed traffic between your device and the VPN server. The local network can still observe the connection and traffic volume. The VPN operator becomes a point of trust. Keep HTTPS enabled and check certificate warnings.

Rabbit Hole does not promise anonymity, protection from phishing or access to specific websites. The pilot has no planned category-based website filters. Network restrictions, hosting policies, abuse controls and legal obligations may still affect connectivity.

## Privacy and support

If you first start the bot through an invitation link, the bot records which Telegram account invited you. The inviter sees aggregate counts only.

The bot will use a Telegram user ID, order and payment references, subscription dates, access credentials and usage counters. The proposed checkout requests no phone number or email. Telegram and hosting providers have their own data practices. The pilot must document actual logging and retention before accepting payments.

Use `/paysupport` for payment issues once the bot launches. If activation is delayed, keep your order reference and avoid paying twice. Never post credentials, subscription links, QR codes or payment receipts in public GitHub issues.

## Implementation plan

- Build the Telegram bot in Go with PostgreSQL and River for durable jobs.
- Verify Stars payments and record each Telegram charge ID once. Reconcile uncertain 3x-ui responses before retrying.
- Issue unique VLESS credentials per subscriber and server. Deliver revocable subscription links over HTTPS.
- Test refunds, expiry, quota enforcement and backup recovery on one server before adding a second location.

The public documentation is in English. The pilot bot will speak Russian.
