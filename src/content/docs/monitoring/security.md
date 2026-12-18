---
title: Security monitoring
description: What the Security tab of a Testomato project shows, how WordPress vulnerabilities and network exposure are detected, and how to turn security monitoring on or off.
sidebar:
  order: 6
---
Security monitoring checks your website every night for known vulnerabilities. The results are on the project's **Security** tab, which shows:

- **WordPress vulnerabilities** on every plan, if the site runs WordPress.
- **Network exposure** on paid plans, which lists the open ports and services anyone on the internet can see.
- **Post-quantum encryption**, explained on [its own page](/monitoring/post-quantum/).

The number next to the Security tab counts the open WordPress vulnerabilities and the Common Vulnerabilities and Exposures (CVEs) found by the network exposure scan. Exposed ports are not counted.

## Turn it on or off

Security monitoring is on for every new project. To change it, open the project's **Settings** and use the **Security monitoring** switch.

When it is off, the Security tab is hidden and the site is no longer checked.

## WordPress vulnerabilities

Testomato reads the HTML of your project's URL, the same page your visitors see. Nothing is installed on your site and no login is needed. From the HTML it detects whether the site runs WordPress, the WordPress version, and the plugins and themes with their versions.

The detected versions are compared with the vulnerability databases of [Wordfence Intelligence](https://www.wordfence.com/threat-intel/vulnerabilities/) and [NVD](https://nvd.nist.gov/). If the site does not run WordPress, the Security tab shows only network exposure and post-quantum encryption.

**Security score** starts at 100. Each critical vulnerability takes off 40 points and every other one 15.

![The Security score card showing 0/100 and 36 known vulnerabilities](/img/monitoring/security/security-score.png)

**Vulnerabilities** lists each one with its severity, the affected plugin, theme or core version, and the version that fixes it. Update the component to that version to resolve it.

![The Vulnerabilities card listing two WooCommerce vulnerabilities with their severity, CVSS score and fixed version](/img/monitoring/security/vulnerabilities.png)

The severity comes from the vulnerability's [CVSS](https://www.first.org/cvss/) score:

| Severity | CVSS score |
| --- | --- |
| **Critical** | 9.0 and higher |
| **High** | 7.0 to 8.9 |
| **Medium** | below 7.0 |
| **Known** | no score published |

**Detected stack** lists the WordPress version, plugins and themes found on the page.

![The Detected stack card listing the WordPress version and three plugins with their versions](/img/monitoring/security/detected-stack.png)

:::note

Only the project's URL is checked, not other pages of the site.

:::

## Network exposure

Available on paid plans. Testomato looks up your site's IP address in [Shodan](https://www.shodan.io/), a search engine that scans the internet for open ports. It shows the address, the hosting provider and the open ports with the service running on each.

![The Network exposure card with the address, hosting provider, ports 80 and 443 marked Common, and the Changes list](/img/monitoring/security/network-exposure.png)

| Port label | What it means |
| --- | --- |
| **Common** | Port 80 or 443, which every website uses. |
| **Known** | Was already open at the first scan. |
| **New** | Opened since the first scan. |
| **Flagged** | A port that is usually risky to expose, such as FTP, SSH, remote desktop or a database. |

Shodan can also list CVE numbers for a service, based on the version the service reports. Treat these as a lead to verify, not a confirmed vulnerability. The **Changes** list shows ports and CVEs that appeared or disappeared since the first scan.

The scan runs every night. To scan sooner, click **Scan now**, which works once an hour and needs edit permission on the project.

:::note[When the scan shows little or nothing]

- **Behind a CDN** such as Cloudflare, the IP address belongs to the CDN, so the scan is skipped.
- **On shared hosting or behind a load balancer**, some of the ports may belong to your provider, not to your site.
- **An IPv6-only site** cannot be checked, because Shodan indexes IPv4 addresses.
- **No ports on record** means Shodan's data for the address is incomplete, not that nothing is listening.

:::

To check any domain without an account, use the free [Network Exposure Checker](https://testomato.com/tools/network-exposure/).

## Check security with an AI assistant

An AI assistant connected to the [MCP server](/mcp/) can list a project's open vulnerabilities and network exposure findings, and turn security monitoring on or off. The assistant connects with your [personal access token](/account/api-tokens/), so it can only see and change what your role on the project allows, and you can revoke the token at any time.

## Alerts

Security findings don't send alerts yet. Check the Security tab to see them. If alerts for security findings would help you, write to [support@testomato.com](mailto:support@testomato.com).
