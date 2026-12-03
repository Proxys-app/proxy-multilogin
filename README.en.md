[![proxys.app: dedicated Brazilian mobile proxy](assets/banner-en.png)](https://proxys.app/en)

# Multilogin proxy setup: Brazilian mobile proxy (proxys.app)

[Português](README.md)

A practical proxy setup guide for Multilogin: where host, port, username and password go, how to validate the IP, and the most common mistakes.

Quick checklist below. The full step-by-step guide: **[Mobile Proxy in Multilogin: step by step](https://proxys.app/en/blog/proxy-no-multilogin)**.

## What you need at hand

- Your Mobile Proxy credentials: host, port, username, and password (under My Proxies in the dashboard).
- The protocol you're on — SOCKS5 or HTTP (switchable in the dashboard at no cost).
- A fresh Multilogin profile (or an existing one with no proxy configured yet).

## Configuring the proxy on the profile

- Connection type: pick SOCKS5 or HTTP, matching your proxy's protocol.
- Address/host: your proxy host (something like yourproxy.proxys.host).
- Port: the numeric port from your credentials.
- Username and password: the proxy's authentication credentials — not your dashboard login.

## Common errors and fixes

- Proxy check fails immediately: an extra space copied along with host/username/password, or a protocol mismatch (profile set to SOCKS5 while the proxy is in HTTP mode, or vice versa).
- It worked and then stopped: the IP may have just rotated — the switch takes a few seconds to settle; test again before touching the configuration.
- Pages keep asking for verification: check whether more than one profile is using the SAME proxy — every profile that needs its own identity needs its own dedicated IP.

## Plans

| Plan | Price | Bandwidth |
|---|---|---|
| Daily | $4.99 | Unlimited |
| Weekly | $23.99 | Unlimited |
| Monthly | $67.99 | Unlimited, with on-demand IP rotation |
| Pay-as-you-go | from $0.99 | Limited to the GB purchased |

Card or Pix, active within minutes. Prices as of December 2026; current prices at [proxys.app/en/plans](https://proxys.app/en/plans).

## Other repositories

- **Languages:** [Python](https://github.com/Proxys-app/proxy-api-python) · [Node.js](https://github.com/Proxys-app/proxy-api-node) · [PHP](https://github.com/Proxys-app/proxy-api-php) · [Go](https://github.com/Proxys-app/proxy-api-go) · [Java](https://github.com/Proxys-app/proxy-api-java) · [C#](https://github.com/Proxys-app/proxy-api-csharp) · [cURL](https://github.com/Proxys-app/proxy-api-curl)
- **Antidetect browsers:** [AdsPower](https://github.com/Proxys-app/proxy-adspower) · [BitBrowser](https://github.com/Proxys-app/proxy-bitbrowser) · [DICloak](https://github.com/Proxys-app/proxy-dicloak) · [Dolphin Anty](https://github.com/Proxys-app/proxy-dolphin-anty) · [GeeLark](https://github.com/Proxys-app/proxy-geelark) · [GoLogin](https://github.com/Proxys-app/proxy-gologin) · [HideMyAcc](https://github.com/Proxys-app/proxy-hidemyacc) · [Incogniton](https://github.com/Proxys-app/proxy-incogniton) · [ixBrowser](https://github.com/Proxys-app/proxy-ixbrowser) · [Kameleo](https://github.com/Proxys-app/proxy-kameleo) · [Linken Sphere](https://github.com/Proxys-app/proxy-linken-sphere) · [MoreLogin](https://github.com/Proxys-app/proxy-morelogin) · [Multilogin](https://github.com/Proxys-app/proxy-multilogin) · [Octo Browser](https://github.com/Proxys-app/proxy-octo-browser) · [Undetectable](https://github.com/Proxys-app/proxy-undetectable) · [Vision Browser](https://github.com/Proxys-app/proxy-vision-browser) · [VMLogin](https://github.com/Proxys-app/proxy-vmlogin)
- **All examples:** [api-examples](https://github.com/Proxys-app/api-examples)

## Support

[suporte@proxys.app](mailto:suporte@proxys.app) · [Telegram](https://t.me/proxysapp_suporte) · [proxys.app](https://proxys.app/en)

MIT License.

Multilogin is a trademark of its respective owner; this repository is a setup guide by proxys.app.
