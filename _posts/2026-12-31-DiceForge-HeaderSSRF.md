---
title: "DiceForge - Bugforge Weekly Challenge"
date: 2026-12-31 18:00:00 +0000
categories: [BugForge, SSRF]
tags: [bugforge, ctf, offensive-security, api-security, ssrf, ip-spoofing, gobuster]
image:
  path: /assets/images/bugforge/diceforge/SSRF/diceforge_banner.svg
  alt: DiceForge - SSRF and IP-Spoofed Access Control Bypass
---

A casino-themed BugForge lab where rolling dice is just the decoy. The real game is getting the server to trust a header it never should have - and out of a dozen IP-spoofing headers, only one of them actually works.

> **Platform:** BugForge Labs   **Category:** Web Application Exploitation   **Vulnerability:** IP-based Access Control Bypass via Spoofed Client-IP Header

## Opening the Lab

As always, I opened the lab and the first thing it lets you do is roll the dice. Nothing fancy on the surface - roll, see a number, repeat. But under the hood, every roll fires a `POST` request to `/api/roll`, and the response keeps a running grand total.

[![Roll Request and Response](/assets/images/bugforge/diceforge/SSRF/roll-response.png)](/assets/images/bugforge/diceforge/SSRF/roll-response.png)
*Every dice roll hits `/api/roll` and returns a `grandTotal` in the JSON response*

That `/api/` path stuck in my head for later.

While the dice were rolling, I ran `gobuster` on the side to see what else was sitting on the server.

## Seeing Through Gobuster

I pointed gobuster at `/api/admin/` directly, and it turned up a `config` file - but it came back `403 Forbidden`.

[![Gobuster Hits config Under api/admin](/assets/images/bugforge/diceforge/SSRF/gobuster-admin.png)](/assets/images/bugforge/diceforge/SSRF/gobuster-admin.png)
*Gobuster finds `config` under `/api/admin/`, status 403*

That alone felt fishy - a 403 usually means the path exists, something just doesn't want you looking at it.

Digging a bit deeper, I realized the path gobuster found wasn't the exact one I'd been testing against with `curl`. So I started guessing around it, using the `/api/` prefix I'd already spotted from the dice roll request:

```
/config               --> 200
/api/config           --> 200, guessed from the /api/ prefix used by /api/roll
/api/admin/config     --> 403, guessed /admin because it felt like the natural next step
```

[![curl -I chain across config, api/config, and api/admin/config](/assets/images/bugforge/diceforge/SSRF/curl-config-chain.png)](/assets/images/bugforge/diceforge/SSRF/curl-config-chain.png)
*`/config` and `/api/config` both return 200, but `/api/admin/config` comes back 403*

`/api/admin/config` existing at all - even behind a 403 - was the interesting part. Something was gatekeeping that route specifically.

## Reading the Response Headers

Running the request through `curl -i` to see the full response body and headers confirmed it was a clean, deliberate block rather than a server error:

[![curl -i showing the Forbidden JSON body](/assets/images/bugforge/diceforge/SSRF/curl-forbidden.png)](/assets/images/bugforge/diceforge/SSRF/curl-forbidden.png)
*`curl -i` on `/api/admin/config` returns `403` with `{"error":"Forbidden"}`*

A 403 with a clean `{"error":"Forbidden"}` body on an endpoint that otherwise "exists" is a classic sign of an IP allowlist - something on the server is probably checking where the request claims to come from, likely to reserve `/api/admin/config` for localhost only.

That meant it was time to start lying about my IP.

## Spoofing Every IP Header I Could Think Of

I threw every IP-related header I know of at the endpoint, all pointed at `127.0.0.1`:

```
X-Forwarded-For: 127.0.0.1
X-Real-IP: 127.0.0.1
X-Client-IP: 127.0.0.1
Client-IP: 127.0.0.1
True-Client-IP: 127.0.0.1
CF-Connecting-IP: 127.0.0.1
Fastly-Client-IP: 127.0.0.1
X-Originating-IP: 127.0.0.1
X-Remote-IP: 127.0.0.1
X-Remote-Addr: 127.0.0.1
X-Cluster-Client-IP: 127.0.0.1
X-Custom-IP-Authorization: 127.0.0.1
Forwarded: for=127.0.0.1
```

Every single one of them came back `403 Forbidden` - except one.

## Finding the One Header That Works

`X-Client-IP: 127.0.0.1` was the only header the server actually trusted. Sent on its own, it bypassed the access control completely and `/api/admin/config` returned `200` - with the flag sitting right inside the response.

[![X-Forwarded-For fails with 403, X-Client-IP succeeds with 200 and the flag](/assets/images/bugforge/diceforge/SSRF/curl-bypass-flag.png)](/assets/images/bugforge/diceforge/SSRF/curl-bypass-flag.png)
*`X-Forwarded-For` still gets a 403, but `X-Client-IP: 127.0.0.1` returns `200` with the config - flag included in `apiSecret`*

The response body confirmed it:

```json
{"appName":"DiceForge","version":"1.0.0","apiSecret":"bug{MtDWMZPQrDhAb91o0eHFNhLnnCXnvr2g}","maxDicePerRoll":20,"maxDiceTypes":7,"rateLimit":100}
```

Out of a whole list of plausible proxy/CDN headers, the backend was only parsing that one. A good reminder that these access checks are often implemented by grabbing a single header name out of a list, rather than validating client IP properly at the network layer - and the only way to find which one is to just try them all.

## How Could This Be Fixed?

| Issue | Fix |
|---|---|
| Access control decision trusts a client-supplied header (`X-Client-IP`) | Never trust IP information from headers that originate client-side; determine client IP at the network/proxy layer, not from arbitrary request headers |
| Multiple spoofable IP headers accepted at all | Standardize on a single trusted header set only by your own reverse proxy, and strip/ignore any client-supplied version of it at the edge |
| Sensitive admin endpoint reachable at all without authentication | Pair IP allowlisting (if still used) with actual authentication on admin routes - IP alone should never be the only gate |

## Key Takeaways

- **A 403 is a clue, not a dead end.** It usually means the resource exists and something is actively blocking you - which is more useful than a 404 ever is.
- **Watch the API paths you're already using.** The `/api/` prefix from the dice-roll request is what pointed me toward `/api/config` and eventually `/api/admin/config`.
- **IP allowlists are only as strong as the header they trust.** If a server reads client IP from a header instead of the actual connection, any header you can set yourself becomes a potential bypass.
- **Don't stop after one header fails.** There are a dozen "common" IP headers in the wild (`X-Forwarded-For`, `X-Real-IP`, `CF-Connecting-IP`, etc.) - spoofed access control bugs often hinge on the one specific header name the backend actually reads, which won't always be the obvious one.

---

> *Happy Hacking!*
>
> **Writeup by:** Rabin Gaire
>
> **Challenge:** BugForge - DiceForge