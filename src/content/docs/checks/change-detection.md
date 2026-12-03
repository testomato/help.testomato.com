---
title: Change detection
sidebar:
  label: Change detection
  order: 10
---

The **is unchanged** operator tells you when a value on the page changes, such as the title, the `<h1>`, the canonical link or the robots meta tag. You don't type the expected value. Testomato remembers the value it found and alerts you when a later run finds a different one.

## How it works

1. Add a rule, pick what to watch, for example **HTML Title Tag**, and choose the operator **is unchanged**. The rule needs no value.
2. The first run stores the value it finds on the page as the baseline, and the rule passes. The check shows the stored value next to the rule, with the date it was stored.
3. A later run with a different value fails the rule. The failure shows both values, for example `HTML Title Tag changed from "Pricing" to "Pricing – Black Friday"`.
4. If the change was intended, open the check and click **Accept new value** on the failing rule. The new value becomes the baseline, and Testomato runs the check again.

A detected change is an error, like any other failed rule, so it sends an alert.

## What counts as a change

- A different value. Differences in whitespace only don't count.
- A value that appears where there was none. If the element was missing on the first run, the absence is the baseline.
- A value that disappears.

A run that gets an error page (a `4xx` or `5xx` status), an empty response or a timeout doesn't store or compare anything. The page wasn't there to read. A **HTTP Status Code** rule is the exception: it reports a change from `200` to `503`, but it never stores an error status as its first baseline.

## What you can watch

The operator works for every rule type whose value Testomato can read from the page, such as the status code, the title, meta tags, headings, the canonical link, Open Graph and Twitter tags, JSON-LD properties and the Content Security Policy. It isn't offered for whole-page content (**HTML Source Code**, **Page Content (Text)**) or for **HTTP Response Header**.

## On a group

An **is unchanged** rule on a group needs no value either, so one rule covers every check in the group. Each check keeps its own baseline, and a check added to the group later stores its own on its first run.

## When the baseline is reset

Testomato drops a baseline, and the next run stores a fresh one, when:

- you change the rule's type or operator, or remove the rule;
- you change the check's URL;
- you change an option that changes what Testomato downloads, such as following redirects or extra HTTP headers;
- you change the group's sign-in or extra HTTP headers, which resets every check in the group;
- you move the check to another group.
