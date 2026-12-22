---
title: SEO and social tags
sidebar:
  label: SEO and social tags
---

Testomato can check the parts of a page that search engines and social networks read, such as the title, headings and meta tags. You add them as rules in the **Rules** card of a check or a group. To add a full set of them in one click, use the [SEO presets](/checks/seo-presets/).

## Title, description and H1

Use **is present** to make sure the page has a title, a meta description or an `<h1>`. To keep the text within a certain length, use **is longer than** and **is shorter than** with a number of characters.

For **H1 Heading**, the **equals** operator counts the headings, so **equals** `1` means the page has exactly one `<h1>`. If the heading is only a logo, Testomato reads the image's `alt` text.

## Other SEO tags

You can also check the canonical link, robots meta tag, viewport, charset and the `lang` attribute of the page. **is present** is usually all you need, but you can check for a specific value too, with the same operators as in [string checks](/checks/string-checks/).

## Image alt attributes

**Images Without alt Attribute** counts the images that have no `alt` attribute. Set it to **equals** `0` to get an alert when one is missing. Images with an empty `alt=""` are fine, because that's how decorative images are marked.

## Open Graph and Twitter Cards

[Open Graph](https://ogp.me/) and Twitter Card tags control how a page looks when someone shares it:

```html
<meta property="og:title" content="content..."/>
<meta property="og:image" content="content..."/>
<meta name="twitter:card" content="content..."/>
```

Each tag has its own rule type, including article tags such as `article:published_time`. To find one, open the rule type dropdown in the **Rules** card and type the tag's name, for example `published`.

## Check SEO and social tags with an AI assistant

An AI assistant connected to the [MCP server](/mcp/) can list every rule type, look at the checks in your project and suggest which rules to add. It can then add or change them for you.
