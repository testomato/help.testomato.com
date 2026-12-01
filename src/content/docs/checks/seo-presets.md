---
title: SEO presets
sidebar:
  label: SEO presets
  order: 6
---

An SEO preset fills the rules with a curated on-page SEO audit in one click. Testomato offers two presets:

- **SEO basics** checks only what is critical. A failure means a real indexing or snippet problem, so a healthy indexable page passes all of it.
- **SEO best practices** adds quality checks to the basics: title and description lengths, Open Graph tags, structured data and image `alt` attributes.

## What the presets check

**SEO basics:**

- The page answers with status `200`.
- The page has a `<title>`, a meta description, an `<h1>` and a canonical link.
- Neither the robots meta tag nor the `X-Robots-Tag` header says `noindex` or `none`. A page without a robots meta tag passes, because the default is `index, follow`.
- The page has a viewport meta tag.

**SEO best practices** adds:

- Exactly one `<h1>`.
- A title longer than 30 and shorter than 60 characters.
- A meta description longer than 70 and shorter than 160 characters.
- A canonical link that starts with `https://`.
- The `og:title`, `og:description`, `og:image` and `og:url` Open Graph tags.
- A `lang` attribute on `<html>` and a charset declaration.
- No `<img>` without an `alt` attribute.
- JSON-LD structured data with a `@type`.

## Where to find them

The presets are in the **Rules** card:

- when you add a check, once the page has loaded, and
- when you add or edit a group.

A preset replaces the rules in the card. Click the same preset again to bring your previous rules back. Every rule stays editable, so you can change a threshold or remove a rule before you save.

## Presets on a group

Rules saved on a group run on every check in that group, including checks you add to the group later. One click on a group covers all its pages, with no need to add the preset check by check.

Group rules don't run on the favicon, robots.txt, sitemap and 404 checks. Those checks download a file or an error page, not a page of your site, so they keep only their own rules.

:::note
Testomato checks the HTML the server returns, without running JavaScript. A page that renders its head tags in the browser fails the presence rules, even though the tags look fine in a browser. Server-rendered tags are the safe choice for search engines too.
:::
