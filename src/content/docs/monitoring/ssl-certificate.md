---
title: SSL certificate
description: How Testomato alerts you before an HTTPS certificate expires and when the HTTP version of your site does not redirect to HTTPS, and how to fix each.
sidebar:
  order: 9
---
For every project whose URL starts with `https://`, Testomato checks the site's certificate and its HTTP to HTTPS redirect once an hour. Both are set in the project's **Settings**, in the **SSL certificate** section. You need the **Edit Project Settings** [permission](/account/roles-and-permissions/) to change them.

<img src="/img/monitoring/ssl-certificate/ssl-certificate-card.png" width="560" height="234" alt="The SSL certificate section of the project settings with the alert period, the certificate expiry date and a working HTTP to HTTPS redirect">

## Certificate expiry alert

**Alert before expiration** sets how many days before the certificate expires you are warned, from 30 days to the day it expires.

### When the expiry alert is sent

The alert is sent when the certificate has as many days left as the period you chose, or fewer. It is also sent when Testomato cannot connect to the site to read its certificate.

The alert is sent once. After the certificate is renewed, the next alert can be sent when the new one nears its expiry.

### Who gets the expiry alert

The alert is an email to every project member who has email alerts on for the project.

### Renew the certificate

Renew the certificate with your hosting provider or certificate authority, and install it on the server. If the certificate renews automatically, for example with [Let's Encrypt](https://letsencrypt.org/), check that the renewal job runs.

To check the certificate right after a change, use the free [SSL checker](https://testomato.com/tools/ssl-checker/). Testomato picks up the new expiry date within an hour.

## HTTP to HTTPS redirect

**HTTPS only** checks that the `http://` version of your project's URL redirects to HTTPS. It is on by default. Below the switch, the section shows the last result:

| Result | What it means |
| --- | --- |
| **HTTP redirects to HTTPS** | The `http://` address ends up on an `https://` address. |
| **HTTP does not redirect to HTTPS** | The `http://` address loads without HTTPS, or redirects to another `http://` address. |
| **The HTTP variant could not be reached** | Nothing answered on `http://`, for example because port 80 is closed. This is not a failure. |
| **Not checked yet** | The check has not run since it was turned on. |

Only the final address counts. A redirect from `http://example.com` to `https://www.example.com` passes.

### When the redirect alert is sent

When the redirect fails, Testomato opens an incident, **HTTP is not redirected to HTTPS**, and alerts you through the channels you use for the project. When the redirect works again, the incident is resolved and you are notified.

An unreachable `http://` address never opens an incident and never resolves one.

### Fix the redirect

Set up a permanent redirect (`301`) from HTTP to HTTPS on your server, at your hosting provider or at your CDN. Many hosts and CDNs have a single switch for it, often called **Always use HTTPS** or **Force HTTPS**.

If the site must answer on HTTP, turn off the **HTTPS only** project setting.

## Further reading

- [Transport Layer Security](https://developer.mozilla.org/en-US/docs/Web/Security/Defenses/Transport_Layer_Security), how HTTPS encryption and certificates work
- [Post-quantum encryption](/monitoring/post-quantum/), which is also checked for HTTPS projects
- [Redirect checks](/checks/redirect/), to check any other redirect
