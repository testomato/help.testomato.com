---
title: Templates
description: Save a set of rules once and use it in many checks, with variables for the values that differ.
sidebar:
  order: 4
---
A template is a saved set of rules that you can use in many [checks](/glossary/#check), in any of your projects. When you change the template, every check that uses it changes too.

If the checks are all in one project and should share other settings as well, such as the monitoring interval or a sign-in, use a [group](/monitoring/groups/) instead.

## Create a template

1. Open **Templates** in the left menu.
2. Click **Add rules template**.
3. Enter a **Template name**.
4. Click **Add rule** and set up each rule as you would in a check.
5. Click **Save template**.

<div class="screenshot">

![The New template form with the name SEO basics and one rule, HTML Title Tag is present](/img/monitoring/templates/template-editor.png)

</div>

## Apply a template to a check

1. Open the check, or add a new one.
2. Under **Apply a template**, choose the template. You see this section once you have at least one template.
3. If the template has [variables](#use-variables), fill in their values.
4. Save the check.

<div class="screenshot">

![The Apply a template section of a check, with the SEO Basics template selected and its rule, HTML Title Tag is present, listed below](/img/monitoring/templates/apply-template.png)

</div>

A check can use one template. The template's rules run together with the check's own rules and the rules of its group.

When you add a [form check](/checks/form-checks/) or use **Add multiple**, there's no **Apply a template** section. To apply a template to those checks, open each one after saving and choose the template there, one check at a time.

## Use variables

Use a variable when a rule is the same for every check but the value differs. Write any name between percent signs in the rule's value, such as `%phrase%`, then enter a value for it in each check that uses the template. The value can be anything the rule's type and operator accept.

For example, a template could have the rule `Page Content (Text) contains %phrase%`. The check for one page could use `He had been an artisan of famed excellence`, a sentence from that page. The check for another page would use a different sentence from its page.

<div class="screenshot">

![A template rule, Page Content (Text) contains %phrase%, in the template editor](/img/monitoring/templates/variable-rule.png)

</div>

<div class="screenshot">

![The Apply a template section of a check, with Variable template selected and its variable filled in with He had been an artisan of famed excellence](/img/monitoring/templates/variable-value.png)

</div>

Variable names can't contain spaces. If you use the same variable in several rules, you fill it in once per check. Every variable needs a value before you can save the check.

The template editor also suggests `%testomato.page.url%`, which stands for the URL of the page being checked. In a check's own rules and in group rules, Testomato fills it in for you. In a template, each check asks for it like any other variable, so enter the page's URL.

## Edit a template

Open **Templates** and click **Edit template**. Every check that uses the template runs the new rules from its next run.

Adding a variable to a template that checks already use leaves those checks without a value for it. Open each check and fill in the value. Until you do, the check searches the page for the variable as literal text, such as `%phrase%`, and fails.

## Delete a template

Open **Templates** and click **Delete**. You can't undo this.

Checks that use the template stay, but they stop running its rules from their next run. A check that was failing on one of those rules can start passing even though the page hasn't changed. Before you delete a template, add any rules you still need to the checks or their group.

## Templates in shared projects

Templates belong to your account, not to a project. Other members of a project can't choose your templates for their checks, and you can't choose theirs.

## Manage templates with an AI assistant

An AI assistant connected to the [MCP server](/mcp/) can list, create, edit and delete your templates. It can also apply a template to a check and fill in its variables.
