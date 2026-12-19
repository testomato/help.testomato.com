---
title: Project settings
description: What the settings of a Testomato project do, including the common error check, the request timeout and delay, the user agent and the public status badge.
sidebar:
  order: 8
---
To open a project's settings, open the project and click **Project Settings**.
You need the **Edit Project Settings** [permission](/account/roles-and-permissions/) to see most sections.

## Project-wide settings

These apply to the whole project and to every member.

- **Check all project pages for common error messages** fails a check when the page contains a known error message, such as a PHP error, a database error or a debugger page. On by default. See [Common server errors](/checks/common-server-errors/) for the full list.
- **Send browser push notifications for this project** sends new and resolved incidents to members who turned on [browser push](/notifications/channels/#browser-push). On by default.
- **Security monitoring** checks the site for known vulnerabilities and shows them on the Security tab. On by default. See [Security monitoring](/monitoring/security/).

## Monitoring

**Monitoring interval** sets how often all checks in the project run, from every minute to every week. Intervals faster than your plan allows are not listed. **Never** stops the checks. A [group](/monitoring/groups/#monitoring-interval) can run its checks on its own interval.

**Monitoring location** is the city the checks run from. See [Choose a monitoring location](/monitoring/uptime/#choose-a-monitoring-location) for when changing it helps.

## Uptime

**Uptime period** sets how often Testomato checks that the site is available. Uptime monitoring is a paid feature. See [Uptime monitoring](/monitoring/uptime/).

## Status badge

The status badge is an image you can put on your website, in a footer or in a README. It shows whether the site is up, degraded, down or unknown, and its uptime over the last 30 days when uptime monitoring is on. It never shows the project name or the monitored URLs.

![The status badge showing up and 99.97% uptime](/img/monitoring/project-settings/status-badge.png)

The badge is off by default. To add it to a page:

1. Turn on **Enable public status badge**.
2. Choose **HTML**, **Markdown** or **URL** and copy the code.
3. Paste it into your page or README.

The badge address looks like `https://testomato.com/badge/<token>.svg` and refreshes at most once a minute.

The token in the address is not guessable, but anyone who has the address can see the badge. To stop an address from working, click **Regenerate token**. The old address stops working at once, so update the code wherever the badge is embedded. Turning the badge off also stops the address, and turning it on again keeps the same token.

For a full public page with uptime history and incidents, use a [status page](/monitoring/status-pages/).

## Notifications

**Notifications** sets which of your connected channels alert you about this project and how sensitive the alerts are. Each member sets their own. See [Alert settings](/notifications/settings/).

## Request & timing

These settings apply to every check in the project.

| Setting | Default | What it does |
| --- | --- | --- |
| **User agent** | [Testomatobot](/bot/about/) | The `User-Agent` header sent with every request. Pick a browser from the list or enter your own. |
| **Timeout** | 7 seconds | How long a [check](/glossary/#check) waits for the page, from 1 to 30 seconds. A slower page fails the check with a timeout. |
| **Bulk request delay** | 50 ms | The pause between two connections to the same server when several checks run at once, from 0 to 1000 ms. |

Raise the timeout if a slow page fails checks with timeouts while it works in a browser. Raise the bulk request delay if your server or firewall blocks Testomato when many checks run together. See [DDoS protection](/bot/ddos/).

A `User-Agent` header set in a [group](/monitoring/groups/) replaces the project's user agent for the group's checks.

## SSL certificate

Shown only for projects whose URL starts with `https://`. It sets the certificate expiry alert and the check that HTTP redirects to HTTPS. See [SSL certificate](/monitoring/ssl-certificate/).

## Change settings with an AI assistant

An AI assistant connected to the [MCP server](/mcp/) can change a project's settings, such as its monitoring interval, location, uptime period, timeout, user agent and SSL alert. It can also turn the status badge on or off and give it a new address.
