---
title: MCP server
description: Connect an AI assistant to Testomato through the MCP server to check uptime and incidents and manage projects, checks, members, alerts and status pages.
---
MCP ([Model Context Protocol](https://modelcontextprotocol.io/docs/2026-07-28/getting-started/intro)) is an open standard for connecting AI assistants to other services.

The Testomato MCP server lets an AI assistant use your Testomato account for you. Ask it about uptime, incidents and checks, or have it manage projects, checks, check groups, rule templates, project members, your alerts and status pages.

Ask your assistant what it can do with Testomato, and it lists the [tools](#tools) below.

## Requirements

Every Testomato plan supports MCP access, including the free trial. However, if you were invited to someone else's project and have no plan of your own, you can't use the MCP server.

To use the MCP, you need to create a [personal access token](/account/api-tokens/#create-a-personal-access-token).

## Set up

Every client needs the same two things:

- **Server URL**: `https://testomato.com/api/mcp`
- **Header**: `Authorization: Bearer <your-personal-access-token>`

### Claude Code

```shell
claude mcp add --transport http --scope user testomato https://testomato.com/api/mcp --header "Authorization: Bearer <token>"
```

`--scope user` makes the server available in all your projects.

### VS Code

Run **MCP: Open User Configuration** from the Command Palette and add the server. VS Code asks for your token when the server first starts and doesn't store it in the file.

<div class="scroll-code">

```json
{
  "inputs": [
    {
      "type": "promptString",
      "id": "testomato-token",
      "description": "Testomato personal access token",
      "password": true
    }
  ],
  "servers": {
    "testomato": {
      "type": "http",
      "url": "https://testomato.com/api/mcp",
      "headers": {"Authorization": "Bearer ${input:testomato-token}"}
    }
  }
}
```

</div>

The tools are available in Copilot Chat in Agent mode.

### Codex

Add the server to `~/.codex/config.toml`:

```toml
[mcp_servers.testomato]
url = "https://testomato.com/api/mcp"
http_headers = { "Authorization" = "Bearer <token>" }
```

:::note
Other clients that support remote MCP servers and custom headers work with the same server URL and header. Some clients require sign-in methods the Testomato MCP server doesn't support yet. If yours can't connect, [let us know](/support/).
:::

## Tools

You don't need to use the tool names. Ask in your own words, and the assistant picks the tool. Your client shows the tool name when it asks for permission to use it.

Tools marked **Requires confirmation** show what they will do and wait for your OK. A confirmation works once, within 2 minutes.

<figure>
  <img src="/img/mcp-confirmation-dialog.png" width="420" height="97" alt="Dialog titled testomato asks for your input: Run 10 check(s) of project testomato.com now, outside their schedule? It has a Confirm checkbox and Send and Decline buttons.">
  <figcaption style="font-style: italic; font-size: var(--sl-text-sm);">A confirmation dialog in Claude Code for VS Code</figcaption>
</figure>

### All tools

<details>
<summary>Projects and monitoring</summary>

| Tool | What it does | Requires confirmation |
| --- | --- | --- |
| `list_projects` | Lists your projects | |
| `get_project_status` | Shows a project and whether its site is up | |
| `get_uptime` | Uptime percentage for a period | |
| `get_response_times` | Average, minimum and maximum response time for a period | |
| `list_incidents` | Incidents for a period, newest first | |
| `create_project` | Adds a project for a website | |
| `update_project` | Changes a project's settings, such as its title, how often checks run or uptime monitoring | |

</details>

<details>
<summary>Checks</summary>

| Tool | What it does | Requires confirmation |
| --- | --- | --- |
| `list_tests` | Lists the checks in a project with the result of their last run | |
| `get_test` | Shows one check in full: its rules, template, notice and download options | |
| `list_rule_types` | Lists the rule types, the operators each one accepts and the [SEO presets](/checks/seo-presets/) | |
| `create_test` | Adds a check, with the rules you ask for or the default ones | |
| `add_tests` | Adds one check per URL, up to 100 URLs at once | |
| `update_test` | Changes a check's URL, name, rules, notice, template or download options | |
| `copy_test` | Copies a check into the same group. The copy starts disabled. | |
| `set_tests_enabled` | Enables or disables checks | |
| `move_tests` | Moves checks to another check group in the same project | |
| `find_page_forms` | Lists the forms on a page, to create a form check | |
| `create_form_test` | Adds a [form check](/checks/form-checks/) that submits a form and checks the response. The check is saved under the URL the form submits to, not the page URL. | |
| `delete_test` | Deletes a check | Yes |
| `run_project_tests` | Runs a project's checks now | Yes |
| `list_value_changes` | Lists the changes that [is unchanged](/checks/change-detection/) rules found and that wait for you to accept them | |
| `accept_value_change` | Accepts the new value an **is unchanged** rule found | Yes |

</details>

<details>
<summary>Check groups and rule templates</summary>

| Tool | What it does | Requires confirmation |
| --- | --- | --- |
| `get_project_areas` | Lists the check groups in a project with their rules | |
| `create_area` | Adds a [check group](/monitoring/groups/) with its rules | |
| `update_area` | Changes a check group's name, rules or monitoring interval | |
| `delete_area` | Deletes a check group with all its checks | Yes |
| `list_templates` | Lists your rule templates | |
| `create_template` | Adds a rule template | |
| `update_template` | Changes a rule template. Every check that uses it runs the new rules from its next run. | |
| `delete_template` | Deletes a rule template | Yes |

</details>

<details>
<summary>Members and roles</summary>

| Tool | What it does | Requires confirmation |
| --- | --- | --- |
| `list_project_members` | Lists the members of a project and their roles | |
| `list_roles` | Lists the roles you can give in a project and their permissions | |
| `add_project_member` | Gives a person access to a project by e-mail. They get an e-mail, with a link to set a password if they're new to Testomato. | Yes |
| `update_project_member` | Changes a member's role or sends a pending invitation again, at most once every 10 minutes | |
| `remove_project_member` | Takes a member's access to a project away | Yes |
| `save_role` | Adds a custom role or changes its permissions | |
| `delete_role` | Deletes a custom role you created. Members with the role get the project guest role. | Yes |

</details>

<details>
<summary>Alerts</summary>

| Tool | What it does | Requires confirmation |
| --- | --- | --- |
| `get_notification_settings` | Shows how you are alerted about a project | |
| `update_notification_settings` | Turns your alert channels on or off for a project and changes the alert sensitivity | |

</details>

<details>
<summary>Status pages</summary>

| Tool | What it does | Requires confirmation |
| --- | --- | --- |
| `list_status_pages` | Lists the [status pages](/monitoring/status-pages/) of a project with their scheduled maintenance | |
| `create_status_page` | Adds a status page | |
| `update_status_page` | Changes a status page's address, title, description, colour, password, publishing or checks | |
| `delete_status_page` | Deletes a status page and its subscribers | Yes |
| `add_status_page_maintenance` | Adds a scheduled maintenance to a status page | |
| `remove_status_page_maintenance` | Removes a scheduled maintenance from a status page | Yes |
| `update_status_badge` | Shows the status badge settings, or turns the badge on or off | |
| `rotate_status_badge_token` | Gives the status badge a new address. The old address stops working. | Yes |

</details>

:::note
Write tools follow the same permissions and plan limits as the web app.
:::

:::note
The notification tools change only your own alerts, not those of other members.
:::

## Example prompts

- *What was the uptime of my site last week?*
- *List incidents in the last 3 days.*
- *Add a check for https://example.com/pricing that alerts me when the page title changes.*
- *Invite jane@example.com to my project as a project guest.*
- *Alert me about warnings too, not only errors.*
- *Schedule a maintenance on my status page for Saturday from 8:00 to 10:00 UTC.*

## Limitations

- You can't delete a project through MCP. Use the [web app](https://testomato.com/app/dashboard).
- Running checks only starts them. Ask about incidents a few minutes later to see what failed.
- After you accept a new value for an [is unchanged](/checks/change-detection/) rule, the check shows its failure until it runs again.
- A check group's [sign-in](/monitoring/groups/#protected-by-authentication) and [extra HTTP headers](/monitoring/groups/#extra-http-headers) can be set only in the web app.
- Alert channels are connected in the [account settings](/notifications/channels/#connect-a-channel). A channel that isn't connected sends nothing.
- No tool returns the secrets you set, such as header values, form fields or a status page password.

## Troubleshooting

| Error | Fix |
| --- | --- |
| Every request fails with 401 | Your token expired or was revoked. [Check the token](/account/api-tokens/#use-a-token). |
| "Your current plan does not include access to the Testomato API." | Your account has no plan of its own. This happens when you were invited to someone else's project. |
| "You have reached the project limit of your plan." | Your plan has no room for another project. [Upgrade the plan](https://testomato.com/user/payments/plan) or delete a project you no longer need. |
| "Your current plan does not allow creating more status pages." | Your plan has no room for another status page. [Upgrade the plan](https://testomato.com/user/payments/plan) or delete a status page you no longer need. |
| "The project has reached the user limit of its owner's plan." | Only the project owner can upgrade the plan to add more members. |
| "Project … not found or not accessible." | The ID is wrong, or your role in that project doesn't allow the action. The same applies to a check, check group or template. |
| "Confirmation token expired.", "Confirmation token does not match this action." or "This confirmation was already used." | A confirmation works once, for 2 minutes, and only for the preview you saw. Ask the assistant to try again. |
| "Action cancelled: the user did not confirm it." | You declined the action in your client's dialog. If no dialog appeared, check that your client version supports confirmation dialogs, and update it or its settings if needed. |
| "The invitation was sent less than 10 minutes ago. Please try again later." | An invitation can be sent again at most once every 10 minutes. |
| "The confirmation prompt timed out or the client answered it with an error, so nothing was done." | You didn't answer your client's dialog in time. Ask the assistant to try again. |
