---
title: Roles and permissions
description: Invite people to a Testomato project, choose what each of them can do, and create custom roles.
sidebar:
  order: 4
---
A role decides what a member can do in a project. Each member has a role in each project, so the same person can be an admin in one project and a guest in another.

The left menu lists the projects you own under **My projects**, and the projects other people invited you to under **Shared projects**. Your role matters in shared projects. In your own projects you are always the project admin.

To see who has access, open a project and click **Manage Users**.

## Built-in roles

Every project has three built-in roles: **Project admin**, **Project developer** and **Project guest**. Their permissions can't be changed.

| Permission | Project admin | Project developer | Project guest |
| --- | --- | --- | --- |
| **View Checks Results** | <span class="yes">Yes</span> | <span class="yes">Yes</span> | <span class="yes">Yes</span> |
| **Run Checks** | <span class="yes">Yes</span> | <span class="yes">Yes</span> | <span class="no">No</span> |
| **Edit Checks** | <span class="yes">Yes</span> | <span class="yes">Yes</span> | <span class="no">No</span> |
| **Request API** | <span class="yes">Yes</span> | <span class="yes">Yes</span> | <span class="no">No</span> |
| **Edit Project Settings** \* | <span class="yes">Yes</span> | <span class="no">No</span> | <span class="no">No</span> |
| **Manage Users** | <span class="yes">Yes</span> | <span class="no">No</span> | <span class="no">No</span> |

\* Includes deleting the project.

## Invite someone

You need the **Manage Users** and **Edit Project Settings** permissions.

1. In **Manage Users**, go to **Invite someone new**.
2. Enter their email address and choose a role.
3. Click **Send invite**.

<div class="screenshot">

![Manage users page with the owner, a pending member and the Invite someone new form](/img/account/manage-users.png)

</div>

Someone new to Testomato gets an email with a link to set a password, and is marked **Pending** until they accept. Click **Resend invitation** to send it again, at most once every 10 minutes. Someone who already has an account gets access right away.

The project owner's plan sets how many people a project can have, including the owner:

| Plan | Members per project |
| --- | --- |
| Starter | 5 |
| Professional | 10 |
| Business | 25 |
| Enterprise | Unlimited |

## Change a role or remove someone

Choose a different role next to the member's name, or click **Remove**. To leave a project yourself, click **Leave**.

- You can't change your own role.
- The owner's role can't be changed, and the owner can't be removed.
- A project must always have at least one project admin.

## Custom roles

Create a custom role when the built-in ones don't fit, for example for someone who can run checks but not edit them.

1. In **Roles & permissions**, click **Add custom role**.
2. Name the role and click **Create role**.
3. Switch on the permissions it needs. Changes are saved right away.

<div class="screenshot">

![Custom role named Support with View Checks Results and Run Checks switched on and the other permissions off](/img/account/custom-role.png)

</div>

New roles start with **View Checks Results** on. Keep it on, because members can't open the project without it. A role that invites or removes people needs both **Manage Users** and **Edit Project Settings**.

You can use your custom roles in all your projects, so changing or deleting one affects every project that uses it. Members with a deleted role become project guests. Only the person who created a role can change or delete it.

## Example of roles in a shared project

An agency monitors a client's website, and four people work in the same project.

- The **account manager** is a project admin, so they can invite people and change the project settings.
- The **developer** is a project developer. They update the checks whenever the website changes.
- The **client** is a project guest and can follow the results without changing anything.
- The **support agent** has a custom role with **View Checks Results** and **Run Checks**. They can run a check again to confirm a fix, but they can't edit it.
