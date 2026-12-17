---
title: Glossary
---
This glossary clarifies terminology used in the documentation and UI. Where applicable, the API schema name is shown as a synonym.

## Group

**Definition**: A named set of checks within a project that share rules, a monitoring interval, extra HTTP headers, and sign-in settings.

API schemas and paths sometimes refer to this entity as `Area`. When reading API reference pages, treat `Area` as equivalent to `Group`.

See: [Groups](/monitoring/groups/), [Project Groups](/api/operations/project-groups/)

## Check

**Definition**: A URL that Testomato downloads on every run, together with the rules it verifies about the response.

API schemas and paths sometimes refer to this entity as `Test`. When reading API reference pages, treat `Test` as equivalent to `Check`.

See: [Get test](/api/operations/get-test/), [Project results](/api/operations/project-results/)

## Rule

**Definition**: One condition that Testomato verifies on every run, made of a type, an operator and a value (for example, `HTML Title Tag contains Testomato`). Checks, groups and templates can all have rules.

See: [Get test](/api/operations/get-test/)

## Template

**Definition**: A saved set of rules that you can apply to checks in any of your projects. Templates belong to your account, not to a project.

See: [Templates](/monitoring/templates/)

## Project

**Definition**: One monitored website, with its groups, checks and settings. Each project has its own members and monitoring interval.

See: [Get project](/api/operations/get-project/)

## Status / Simplified status

**Definition**: Project status endpoints provide an overview of a project's health. The `/simple-status` endpoint returns a smaller, easier-to-consume representation.
  
See: [Project status](/api/operations/project-status/), [Simplified project status](/api/operations/simplified-project-status/)
