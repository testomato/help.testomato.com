---
title: Post-quantum encryption
description: What the post-quantum check of a Testomato project means, why it matters now and how to turn on a post-quantum key exchange on your server.
sidebar:
  order: 7
---
Once a day, Testomato checks whether your website negotiates a **post-quantum key exchange** when a browser connects to it. Encrypted traffic protected by a classical key exchange can be recorded today and decrypted later, once quantum computers are able to break it. A post-quantum key exchange closes that gap.

The check is informational. It never sends an alert, and a site that is not post-quantum yet is not broken.

## Where to find the result

- **Security tab → Post-quantum encryption**: the result explained, what to do about it and when the site was last checked.
- **Checks page → SSL certificate card**: one line, **Post-quantum encryption** (green) or **Not post-quantum yet** (red), which links to the Security tab.

![The Post-quantum encryption card on the Security tab showing a post-quantum key exchange](/img/monitoring/post-quantum/security-tab-card.png)

![The Post-quantum encryption card on the Security tab showing Not post-quantum yet](/img/monitoring/post-quantum/security-tab-card-not-yet.png)

If security monitoring is turned off for the project, the Security tab is hidden and the SSL certificate card shows the line without the link.

## What the result means

| Result | What it means |
| --- | --- |
| **Post-quantum key exchange** | The server picked `X25519MLKEM768` on TLS 1.3. Traffic recorded today cannot be decrypted later by a quantum computer. |
| **Not post-quantum yet** | The server speaks TLS 1.3 but picked a classical key exchange, usually `X25519`, even though the post-quantum one was offered. |
| **Not post-quantum: TLS 1.2 or older** | A post-quantum key exchange exists only in TLS 1.3, so the server needs TLS 1.3 first. |
| **Not checked yet** | The check has not run for this site yet. It runs once a day. |
| **Could not tell** | The last check could not determine the key exchange, for example because the connection failed. The result is cleared and the site is checked again the next day. |

`X25519MLKEM768` is a hybrid: it combines ML-KEM-768, the post-quantum mechanism NIST standardized in [FIPS 203](https://csrc.nist.gov/pubs/fips/203/final), with the classical X25519. An attacker would have to break both, so the hybrid is never weaker than X25519 alone.

:::note[What exactly is checked]

- Only websites on HTTPS and port 443 are checked. Projects on the same hostname share one check.
- The check makes a few TLS handshakes the way a current browser does and disconnects. No HTTP request is sent, so the check does not show up as a page view.
- Behind a CDN or a load balancer, the result describes the CDN or the load balancer, because that is what browsers connect to.

:::

## Why it matters now

Every HTTPS connection starts with a key exchange. Today that is almost always X25519 or another elliptic curve, and a large enough quantum computer will be able to break both. No such computer exists yet, but anyone who records encrypted traffic now can keep it and decrypt it later. This is called **harvest now, decrypt later**, and it is why the key exchange has to change before quantum computers arrive, not after.

In December 2026 the timeline moved forward:

- The US Office of the National Cyber Director, NSA and CISA issued a [joint statement](https://www.cisa.gov/news-events/news/joint-statement-recent-advances-cryptographic-and-cybersecurity-capabilities) on recent advances of frontier AI models in mathematics with implications for cryptography. Their assessment is that the advances are not an immediate and widespread threat, but they call on industry and government to upgrade quickly.
- The NSA [urged an immediate acceleration](https://wpnews.pro/news/nsa-pushes-post-quantum-cryptography-but-quantum-computers-not-the-cause) of the move to post-quantum cryptography, citing those AI advances rather than quantum computers.
- Cloudflare [moved its goal of being fully post-quantum](https://blog.cloudflare.com/project-quantum-leap/) from 2029 to 2027. By its figures, 73% of human connections to Cloudflare already use post-quantum encryption.

Browsers are ready: Chrome and Edge from version 131 and Firefox from version 132 offer `X25519MLKEM768` by default, and Apple turned it on in iOS 26 and macOS 26. Whether a connection is post-quantum now depends on the server.

## How to turn it on

You need TLS 1.3 and a TLS library that supports ML-KEM. A new certificate is not needed.

- **nginx** built against OpenSSL 3.5 or newer: the default `ssl_ecdh_curve auto` already offers the hybrid. If your config lists curves, put it first: `ssl_ecdh_curve X25519MLKEM768:X25519:prime256v1:secp384r1;`
- **Apache** with mod_ssl on OpenSSL 3.5 or newer: the same applies. To set the groups yourself, use `SSLOpenSSLConfCmd Groups X25519MLKEM768:X25519:prime256v1:secp384r1`
- **Caddy** and other Go servers: Go 1.24 and newer turn it on by default, unless the config pins a list of curves.
- **Behind a CDN or load balancer**: the setting is on its side. Cloudflare, for example, offers it on every site served over TLS 1.3.

Your operating system may still ship an older OpenSSL. Check with `openssl version` on the server.

To see the result right after a change, use the free [Post-Quantum TLS Checker](https://testomato.com/tools/post-quantum-tls-checker/). The daily check in Testomato picks the change up within a day. From the command line, OpenSSL 3.5 or newer can offer the hybrid alone:

```sh
openssl s_client -connect example.com:443 -servername example.com \
  -tls1_3 -groups X25519MLKEM768 -brief </dev/null
```

A post-quantum server prints `Negotiated TLS1.3 group: X25519MLKEM768`. Any other server fails the handshake.

## What about certificates?

The certificate proves that the server is who it claims to be. It stays classical (RSA or ECDSA) even on a post-quantum connection, and that is less urgent: a forged signature only matters during the connection itself, so recorded traffic does not help an attacker. Public certificate authorities do not issue post-quantum certificates yet. Cloudflare plans to issue its first post-quantum certificates in early 2027.

## Sources

- Cloudflare: [Cloudflare will be fully post-quantum in 2027](https://blog.cloudflare.com/project-quantum-leap/) (December 3, 2026)
- CISA: [Joint Statement on Recent Advances in Cryptographic and Cybersecurity Capabilities](https://www.cisa.gov/news-events/news/joint-statement-recent-advances-cryptographic-and-cybersecurity-capabilities) (December 2, 2026)
- wpnews.pro: [NSA pushes post-quantum cryptography, but quantum computers not the cause](https://wpnews.pro/news/nsa-pushes-post-quantum-cryptography-but-quantum-computers-not-the-cause) (December 2, 2026)
- NIST: [FIPS 203, Module-Lattice-Based Key-Encapsulation Mechanism Standard](https://csrc.nist.gov/pubs/fips/203/final)
