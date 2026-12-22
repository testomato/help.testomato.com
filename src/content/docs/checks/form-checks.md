---
title: Form checks
description: Submit a form on every run and check the response, so you know when a contact, sign-up or search form stops working.
---
A form check submits an HTML form with values you choose and verifies the page that comes back. Use one for any form your site depends on, such as a contact, sign-up or search form.

:::caution
Every run is a real submission. It can send an email, create an account or add a record to your CRM. Use values you can recognize and filter out, such as a dedicated email address, and put the check in a [group](/monitoring/groups/#monitoring-interval) with a longer interval if you want fewer submissions.
:::

## Add a form check

1. Open the project and click **Add form check** below the group's checks.

   <div class="screenshot">

   ![The checks list of the example-shop.com project, with the Add form check button circled below the group's checks, next to Add check and Add multiple](/img/checks/form-checks/add-form-check-button.png)

   </div>

2. Under **Page with the form**, enter a path such as `/contact` or a full URL. Testomato downloads the page and lists its forms. If there is more than one, choose the form to submit. **Preview** shows its fields.
3. Under **Form values**, fill in the values to submit. The list includes hidden fields, which are part of the form but not visible on the page. For example, the WordPress plugin Contact Form 7 adds a hidden field named `_wpcf7` that holds the ID of the form. Hidden fields are already filled in with their values from the page.

   <div class="screenshot">

   ![The Find the form and Form values sections, with the page /contact, one form found, and test values in the Name, Email and Message fields](/img/checks/form-checks/add-form-check.png)

   </div>

4. Under **Check details**, enter a **Name**. You can also add a **Notice** for your team.

   <div class="screenshot">

   ![The Check details section with the name Contact form and an empty, optional Notice field](/img/checks/form-checks/check-details.png)

   </div>

5. Under **Rules**, add a rule for the success message. See [Confirm the submission](#confirm-the-submission).
6. Click **Save form check**.

The check is saved under the URL the form submits to, such as `/contact/send`, not the page the form is on.

At least one field has to be submitted. If all of a form's fields are unchecked checkboxes, select one before you save.

You can also add form checks while adding a URL check. If the page has forms, they are listed under **Detected forms**. The ones you turn on are saved as disabled checks. To start one, click **Set up the form check** in the checks list, fill in the values and save.

## Confirm the submission

A new form check has one rule, `HTTP Status Code equals 200`. Many sites also return 200 when they reject a submission and show the form again with an error, so this rule can pass on a form that doesn't work.

Add a `Page Content (Text) contains` rule with text that appears only after a successful submission, such as `Thank you for your message`.

<div class="screenshot">

![The Rules section with two rules: HTTP Status Code equals 200, and Page Content (Text) contains Thank you for your message](/img/checks/form-checks/rules.png)

</div>

## Edit a form check

Open the check to change its name, notice, form values, rules and download options. You can also [apply a template](/monitoring/templates/#apply-a-template-to-a-check), which isn't possible while you're adding the check. **Save & run** submits the form right away.

Testomato saves a copy of the form when you add the check. If you later change the form on your site, for example by adding a field or changing the URL it submits to, the check keeps using the old copy. To check the new version, add a new form check and delete the old one.

Only members who can edit checks see the form values.

## Forms behind a login

Set up sign-in for a [group](/monitoring/groups/#protected-by-authentication), then add the form check to that group. Testomato signs in before it looks for the form and before every run.

## Forms that can't be checked

- **Forms added by JavaScript**: Testomato reads the HTML the server returns and doesn't run JavaScript, so it doesn't find them.
- **Forms that submit to another domain**: they aren't listed.
- **Forms with a CSRF token**: Testomato submits the token saved with the check, not a new one, so the site rejects it. See [CSRF protection](/checks/CSRF-protection/).
- **Forms with a CAPTCHA**: Testomato can't solve it.

File upload fields are left out of the submission.

If a form can't be checked, add a URL check for the page it's on, with an `HTML Source Code contains` rule for part of the form's markup. This tells you when the form disappears from the page, but not whether it can be submitted. It doesn't work for forms added by JavaScript.

## Manage form checks with an AI assistant

An AI assistant connected to the [MCP server](/mcp/) can find the forms on a page and add a form check with your values and rules. It can also edit a form check's name, notice, rules, template and download options. However, it can't see or change the form values of an existing check. You can only do that in Testomato.

## Further reading

- [Guide to form monitoring](https://testomato.com/blog/form-testing/)
