# LDSA privacy notice

Version 1.3, 12 December 2026. Controller: NaniDev, support@ldsa.site. This notice covers what we process when you visit our pages, buy a license, sign in with Discord, run a supporter license or use the app update feature. Address: Slandrov trg 21, 3310 Žalec, Slovenia.

## The software itself

LDSA runs on your machine. Your server settings, player records, chat and logs stay there; we do not receive them. The software sends **no telemetry**. The daily app update check is on by default and can be disabled in Settings. It fetches `https://license.ldsa.site/feed.json` without account, server or installation identifiers, cookies or credentials. If a newer release is available and automatic installation is supported by your service install, LDSA downloads its signed archive from GitHub release assets; GitHub receives the ordinary connection details (including your public IP address and a generic updater user agent). The archive signature is verified locally before installation. A supporter license adds a separate daily check, described below. Discord alerts go only to the webhook you configure.

If you run LDSA for a community, you are the controller of your players' data (names, ids, IP addresses in logs). That is between you and your players; the software has retention settings that limit how long it keeps player events.

## When you buy a license

| What | Why | Basis | Kept |
|---|---|---|---|
| Name and email you give at checkout, Stripe customer and subscription ids, number of servers, license id and key | Deliver the key, renew it, support you, revoke it on refund or abuse | Contract; fraud prevention (legitimate interest) | While the license is active and for as long as accounting law requires afterwards |
| Payment and tax records (held by Stripe and by us in our books) | Taxes and accounting | Legal obligation | As the law requires |
| Messages you send to support | Answer you | Contract; legitimate interest | Until the matter is closed, then deleted unless a legal duty applies |

We do not sell personal data, do not use it for advertising and do not profile you.

## Supporter license check

While a supporter license is installed, the software checks in with `license.ldsa.site` about once a day (and a minute after start). It sends exactly: the license key, a random installation identifier created on your machine, the number of enabled servers, the software version and the operating system family (for example "windows"). It does **not** send server names, server addresses, ports, player names or ids, chat, logs, file names or hardware identifiers. Like any internet request, the check reaches us from a network address (your public IP address, taken from the connection, not sent by the software). We use it to make sure one license is not used on more servers than it covers, to show you your installations, and to revoke a key that was refunded or abused. Basis: contract and our legitimate interest in preventing misuse. The free edition does not send this check. You can switch it off with `Licensing:OnlineCheck=false`; then supporter features cannot be switched on, because only the license service can confirm that a key is linked to an account. The service keeps each installation's identifier, server count, version, operating system family, the last time it was seen and the network address of the check, together with a short history (at most the 20 most recent addresses) of the addresses that installation has checked in from. We use the addresses to tell a reinstall or a move from additional use, to see how many places a key is used from, and to investigate suspected misuse; they are never used for advertising, are not shared, and nothing is switched off because of an address alone. The addresses are stored as received, are shown to you on your account page only with the last part hidden, and are visible in full only to us. Basis: our legitimate interest in preventing misuse of a paid license. The service deletes installations, with their addresses, that have been silent for 90 days. If you remove an installation on your account page it is deleted at once, together with its addresses.

## Sign in with Discord

A supporter license is activated by linking it to a Discord account: you sign in at `license.ldsa.site` with Discord, and you can then see and manage your keys and installations. We ask Discord for your identifier and email address (scope `identify email`) and store the Discord user identifier and the email if Discord has verified it. We do not receive your Discord password, servers, friends or messages. A short-lived signed cookie keeps you signed in for the session; there are no tracking or advertising cookies. We match a verified email with the email used at purchase to link your keys. Basis: contract. Discord's own privacy notice applies to what Discord processes. To delete your account data, write to support@ldsa.site.

## The license service

The service at `license.ldsa.site` receives Stripe's payment notifications, the supporter license check and Discord sign-in, and serves the update feed and key page. Web server access logs are switched off, and the service logs only errors, not visitors. Cloudflare sits in front of the site and sees visitors' IP addresses as any proxy does; Cloudflare's own notice applies to that.

## Who processes data for us

- **Stripe** (payments, subscriptions, customer portal, receipts).
- **Cloudflare** (DNS and proxy for our domain).
- **Discord** (sign-in, only if you use it).
- Our **server hosting provider** (the machine that runs the license service).
- Our **email delivery provider** (sends your license key); it sees your address and the message.

Some of these may handle data outside the European Economic Area under the safeguards the law requires (such as standard contractual clauses).

## Your rights

You can ask us for access to your data, correction, deletion (as far as no legal duty to keep it applies), a copy in a portable format, and you can object to processing based on legitimate interest. Write to support@ldsa.site. You may also complain to your data protection authority; for us that is the Information Commissioner of the Republic of Slovenia.

## Changes

We update this notice when something changes and show the date at the top.
