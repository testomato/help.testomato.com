---
title: Reports
description: How to read a project's Reports page, including the uptime chart, the response time chart and the issue timeline.
sidebar:
  order: 10
---
The Reports page shows a project's uptime, response times and incidents for a period you choose. To open it, open the project and click **Reports**.

This page is separate from the summaries Testomato sends by email. To change those, see [Email reports](/notifications/#email-reports-and-subscriptions).

## Choose a period

The page opens with the last 30 days. Pick another period at the top, or click the calendar icon to set your own dates.

The period applies to everything on the page except the **Heatmap** view, which always shows the last 30 days.

## Uptime and response time

Both charts use data from [uptime monitoring](/monitoring/uptime/), so they stay empty while it is off.

<div class="screenshot">

![Uptime chart with 24 hourly bars: most are green, one is partly yellow, one is partly red and four are grey](/img/monitoring/reports/uptime-chart.png)

</div>

### Uptime chart

Each bar is one hour for periods of up to 48 hours, and one day for longer periods. Days start at midnight Prague time (CET/CEST).

| Color | Status | Meaning |
| --- | --- | --- |
| <span class="swatch swatch-up"></span>Green | Up | The server answered with any status code below `500`. A `404` counts as up. |
| <span class="swatch swatch-degraded"></span>Yellow | Degraded | The request timed out, for example while waiting for the response. A timeout while connecting counts as down. |
| <span class="swatch swatch-down"></span>Red | Down | The request failed, for example with a connection, DNS or SSL error, or the server answered with a `5xx` status code. |
| <span class="swatch swatch-no-data"></span>Grey | No data | Nothing was measured. |

A bar with several colors shows how that hour or day was split between them. Point to a bar to see the percentages. Time without measurements doesn't lower the uptime percentage.

### Response time chart

<div class="screenshot" style="max-width: 34rem">

![Response time chart with two peaks and a hatched area where nothing was measured](/img/monitoring/reports/response-time-chart.png)

</div>

The chart splits the period into short intervals and shows the slowest response in each one. Point to the line to see an interval's exact times and its median response time.

The average, minimum and maximum for the whole period are below the chart.

A hatched area means that nothing was measured during that time.

## Issue timeline

The timeline shows the incidents of your checks. Each row is a check and each bar is an incident. <span class="swatch swatch-error"></span>Red is an error and <span class="swatch swatch-warning"></span>yellow is a warning, such as a timeout or a slow response. [Alert sensitivity](/notifications/settings/#alert-sensitivity) sets which of the two you are alerted about.

![Issue timeline with five checks and red and yellow bars of different lengths](/img/monitoring/reports/issue-timeline.png)

Click an incident to see its message, start and end, timing and HTTP headers.

### What counts as an incident

An incident starts when a check fails and is resolved when that failure is gone. If a check fails for two different reasons, you see two incidents.

The timeline includes incidents that started before the period, as long as they were still open during it.

### Incidents and alerts

An alert is a message about an incident. The timeline shows every incident of your checks, including those you got no alert for because of your [alert settings](/notifications/settings/), such as a muted project or an alert delay.

The timeline shows only failed [checks](/glossary/#check). Testomato also alerts you about problems that don't come from a check, and you find those elsewhere:

| Alert about | Where to find it |
| --- | --- |
| Downtime | The [uptime chart](#uptime-chart) on this page |
| A security finding | The project's [Security](/monitoring/security/) tab |
| HTTP not redirecting to HTTPS | The [SSL certificate](/monitoring/ssl-certificate/#http-to-https-redirect) section in the project's settings |

If a check also fails during downtime, that failure is in the timeline too.

## Get report data with an AI assistant

An AI assistant connected to the [MCP server](/mcp/) can get a project's uptime, response times and incidents for up to the last 90 days. Its list of incidents also includes security findings and HTTPS redirect failures.
