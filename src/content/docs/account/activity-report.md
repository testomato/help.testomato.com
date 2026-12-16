---
title: Activity report
description: See sign-ins, account changes, project membership changes and billing changes recorded on your Testomato account.
sidebar:
  order: 4
---
The activity report lists security-related events on your account from the last 90 days, newest first. Use it to spot sign-ins or changes you don't recognise.

## Open the activity report

Open [Account settings](https://testomato.com/app/user/settings#activity) and go to **Activity report**. Click **Load more** to see older entries.

Each entry shows:

- What happened
- Who did it, if known
- When it happened
- The shortened IP address it came from, if available

<div class="screenshot">

![Activity report listing notification, API token and sign-in entries, each with a time, and most with a name and IP address](/img/account/activity-report.png)

</div>

## Recorded events

The report shows what you did and what others did to your account or membership. It doesn't show everything other members do in a shared project.

| Area | Event |
| --- | --- |
| Sign-in | Signed in |
| | Failed sign-in attempt |
| Account | Password changed |
| | Account email changed, and the new address confirmed |
| | API key regenerated |
| | [Personal access token](/account/api-tokens/) created or revoked |
| | [Notification channel](/notifications/channels/) connected, changed or disconnected |
| Projects | Project created or deleted |
| | Invitation sent or accepted |
| | Member removed, or left the project |
| | Member role changed |
| Billing | Plan selected, switched, cancelled or resumed |
| | Billing details changed |

When a member deletes a project, the other members get an entry that names who deleted it.

## Limits

- Entries are deleted after 90 days.
- IP addresses are shortened, so they show the network, not the exact device.
- Repeated failed sign-ins are not all listed.

## If you don't recognise an entry

1. [Change your password](https://testomato.com/app/user/settings#security). This also replaces your API key and revokes all your personal access tokens, so update any integration that uses them.
2. Check your account email in [Account settings](https://testomato.com/app/user/settings#profile).
3. Check that your [notification channels](/notifications/channels/) send alerts to the right places.
4. Check the members of your projects.

If you can't sign in or need help, contact support@testomato.com.
