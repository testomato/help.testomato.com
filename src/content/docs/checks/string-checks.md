---
title: String checks
sidebar:
  label: String checks
---

String checks look for text on a page. You add them as rules in the **Rules** card of a check or a group, with one of two rule types:

- **Page Content (Text)** checks the text of the page, without HTML tags, scripts or anything in `<head>`. Use it for text your visitors should see, such as a heading or a price.
- **HTML Source Code** checks the whole source as Testomato downloaded it. Use it for tags, attributes and scripts, such as a tracking code.

Testomato doesn't run JavaScript, so neither type finds text that a script adds in the browser.

## Operators

- **contains** passes when the text is on the page.
- **does not contain** passes when the text isn't on the page. Use it to catch error messages.
- **is exactly** passes when the whole content is the same as your text, so it's best for short responses such as a plain text file.
- **matches pattern** passes when a regular expression matches.
- **does not match** passes when a regular expression doesn't match.

:::tip
String checks are case sensitive, so `Add to cart` doesn't match `Add to Cart`.
:::

## Regular expressions

**matches pattern** and **does not match** use PHP's [regular expression syntax](https://www.php.net/manual/en/reference.pcre.pattern.syntax.php). Enter the pattern on its own, without delimiters such as `/` around it. To ignore case, start it with `(?i)`:

```
(?i)add to (cart|basket)
```

Testomato adds two [modifiers](https://www.php.net/manual/en/reference.pcre.pattern.modifiers.php) to every pattern: `u` for UTF-8 text, and `m`, which makes `^` and `$` match at the start and end of each line.

You can test a pattern at [phpliveregex.com](https://www.phpliveregex.com/).

:::note
To check the title, headings, meta tags or image `alt` attributes, see [SEO and social tags](/checks/semantic/). For other checks of page structure or element counts, see [XPath checks](/checks/xpath/).
:::
