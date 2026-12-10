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

**Read**

| Tool | What it does |
| --- | --- |
| `list_projects` | Lists your projects |
| `get_project_status` | Shows a project and whether its site is up |
| `list_tests` | Lists the checks in a project with the result of their last run |
| `get_test` | Shows one check in full: its rules, template, notice and download options |
| `get_project_areas` | Lists the check groups in a project with their rules |
| `list_rule_types` | Lists the rule types, the operators each one accepts and the [SEO presets](/checks/seo-presets/) |
| `list_templates` | Lists your rule templates |
| `list_value_changes` | Lists the changes that [is unchanged](/checks/change-detection/) rules found and that wait for you to accept them |
| `get_uptime` | Uptime percentage for a period |
| `get_response_times` | Average, minimum and maximum response time for a period |
| `list_incidents` | Incidents for a period, newest first |
| `get_notification_settings` | Shows how you are alerted about a project |
| `list_project_members` | Lists the members of a project and their roles |
| `list_roles` | Lists the roles you can give in a project and their permissions |
| `list_status_pages` | Lists the [status pages](/monitoring/status-pages/) of a project with their scheduled maintenance |

**Write**

| Tool | What it does |
| --- | --- |
| `create_project` | Adds a project for a website |
| `update_project` | Changes a project's settings, such as its title, how often checks run or uptime monitoring |
| `create_test` | Adds a check, with the rules you ask for or the default ones |
| `add_tests` | Adds one check per URL, up to 100 URLs at once |
| `update_test` | Changes a check's URL, name, rules, notice, template or download options |
| `copy_test` | Copies a check into the same group. The copy starts disabled. |
| `set_tests_enabled` | Enables or disables checks |
| `move_tests` | Moves checks to another check group in the same project |
| `find_page_forms` | Lists the forms on a page, to create a form check |
| `create_form_test` | Adds a form check that submits a form and checks the response. The check is saved under the URL the form submits to, not the page URL. |
| `delete_test` | Deletes a check, after you confirm |
| `run_project_tests` | Runs a project's checks now, after you confirm |
| `accept_value_change` | Accepts the new value an **is unchanged** rule found, after you confirm |
| `create_area` | Adds a [check group](/monitoring/groups/) with its rules |
| `update_area` | Changes a check group's name, rules or monitoring interval |
| `delete_area` | Deletes a check group with all its checks, after you confirm |
| `create_template` | Adds a rule template |
| `update_template` | Changes a rule template. Every check that uses it runs the new rules from its next run. |
| `delete_template` | Deletes a rule template, after you confirm |
| `update_notification_settings` | Turns your alert channels on or off for a project and changes the alert sensitivity |
| `add_project_member` | Gives a person access to a project by e-mail, after you confirm. They get an e-mail, with a link to set a password if they're new to Testomato. |
| `update_project_member` | Changes a member's role or sends a pending invitation again, at most once every 10 minutes |
| `remove_project_member` | Takes a member's access to a project away, after you confirm |
| `save_role` | Adds a custom role or changes its permissions |
| `delete_role` | Deletes a custom role you created, after you confirm. Members with the role get the project guest role. |
| `create_status_page` | Adds a status page |
| `update_status_page` | Changes a status page's address, title, description, colour, password, publishing or checks |
| `delete_status_page` | Deletes a status page and its subscribers, after you confirm |
| `add_status_page_maintenance` | Adds a scheduled maintenance to a status page |
| `remove_status_page_maintenance` | Removes a scheduled maintenance from a status page, after you confirm |
| `update_status_badge` | Shows the status badge settings, or turns the badge on or off |
| `rotate_status_badge_token` | Gives the status badge a new address, after you confirm. The old address stops working. |

Write tools follow the same permissions and plan limits as the web app. The notification tools change only your own alerts, not those of other members.

Before a tool marked *after you confirm* acts, the assistant shows what will happen and waits for your confirmation, as a chat message or a dialog depending on your client. These are the tools that delete something, run checks, accept a changed value, add or remove a member, or break a published link.

A confirmation works once and expires after 2 minutes. If what the preview describes changes before you confirm, for example a check group gets another check, the assistant has to ask you again.

## Example prompts

- *What was the uptime of my site last week?*
- *List incidents in the last 3 days.*
- *Add a project for https://example.com.*
- *Run the checks of my site every hour.*
- *Add a check for https://example.com/pricing.*
- *Add a check for https://example.com/pricing that alerts me when the page title changes.*
- *Delete the check for https://example.com/pricing.*
- *Disable the check for https://example.com/pricing.*
- *Show the changes my "is unchanged" rules found.*
- *Add a form check for the contact form on https://example.com/contact.*
- *Invite jane@example.com to my project as a project guest.*
- *Alert me about warnings too, not only errors.*
- *Schedule a maintenance on my status page for Saturday from 8:00 to 10:00 UTC.*

## Limitations

Running checks only starts them, so the assistant can't tell you the results. Wait a few minutes, then ask about incidents to see what failed.

Accepting a changed value doesn't run the check, so the check keeps its failure until its next run. Ask the assistant to run the checks if you don't want to wait.

The sign-in and the extra HTTP headers of a [check group](/monitoring/groups/#protected-by-authentication) can't be set through MCP. Use the [web app](https://testomato.com/app/dashboard).

Alert channels are connected in the [account settings](/notifications/channels/#connect-a-channel). The assistant can turn a channel on or off for a project, but a channel that isn't connected sends nothing.

The assistant can set secrets, such as the values of extra HTTP headers, the fields a form check submits or a status page password. No tool returns them afterwards.

## Troubleshooting

| Error | Fix |
| --- | --- |
| Every request fails with 401 | Your token expired or was revoked. [Check the token](/account/api-tokens/#use-a-token). |
| "Your current plan does not include access to the Testomato API." | Your account has no plan of its own. This happens when you were invited to someone else's project. |
| "You have reached the project limit of your plan." | Your plan has no room for another project. [Upgrade the plan](https://testomato.com/user/payments/plan) or delete a project you no longer need. |
| "Your current plan does not allow creating more status pages." | Your plan has no room for another status page. [Upgrade the plan](https://testomato.com/user/payments/plan) or delete a status page you no longer need. |
| "The project has reached the user limit of its owner's plan." | Only the project owner can upgrade the plan to add more members. |
| "Project … not found or not accessible." | The ID is wrong, or your role in that project doesn't allow the action. The same applies to a check, check group or template. |
| "Confirmation token expired." | You confirmed more than 2 minutes after the preview. Ask the assistant to try again. |
| "Confirmation token does not match this action." | The request or the preview changed after you saw it. Ask the assistant to try again. |
| "This confirmation was already used." | Each confirmation works only once. Ask the assistant to try again. |
| "Action cancelled: the user did not confirm it." | You declined the action in your client's dialog. If no dialog appeared, check that your client version supports confirmation dialogs, and update it or its settings if needed. |
| "The invitation was sent less than 10 minutes ago. Please try again later." | An invitation can be sent again at most once every 10 minutes. |
| "The confirmation prompt timed out or the client answered it with an error, so nothing was done." | You didn't answer your client's dialog in time. Ask the assistant to try again. |
