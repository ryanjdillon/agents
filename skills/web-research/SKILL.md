---
name: web-research
description: Fetch public web pages, cite them, and label every figure as read, estimate or unverified. Use for any research, price, rating, part-number, funding or regulation question.
---

# Web research

Do not give facts from memory as if you read them. Each fact gets a source
that you read in this task, or a label that says it has no source.

## Fetch a page

```sh
curl -sL -m 20 -A "Mozilla/5.0" "<url>" -o page.html -w '%{http_code}\n'
sed 's/<[^>]*>/ /g' page.html | tr -s ' \n' | grep -i -n '<keyword>' | head
```

- Prefer primary sources: the standard, the law, the datasheet, the
  manufacturer, the official register.
- Static HTML pages work. Many shops send only JavaScript, and the text
  that you get is empty. If the text is empty, record the site as not
  readable.
- If the site blocks you or the text is empty, you can read a saved copy
  of the same URL instead. Use only the fallbacks named here: the Internet
  Archive (saved copies).
  `https://archive.org/wayback/available?url=<url>` gives the latest copy.
  Do not use any other proxy, cache, translator or host. A new fallback is
  added to this list by a reviewed change. Label the result as an archive
  copy (see "Labels"). If there is no copy, record the site as not
  readable.
- If your fetch tool already gets the archive copy, do not call the
  archive yourself. Your network can block the archive.
- Do not solve a CAPTCHA, change the user agent or browser fingerprint to
  look like another client, or use a paid proxy, a paid service or Tor. To
  decline a cookie banner is permitted.
- If a search engine gives no usable result, go to the primary sources.

## Budget

- Make 3 or fewer fetch attempts for each item.
- When the budget for an item is spent, label the item and continue.
- Write the result when the items are complete. Do not continue to search
  for a better source without end.

## Labels

Give each figure one label:

- **[read]**: The figure is in text that you fetched in this task. Give the
  full URL and the date that you read it. Do not round the figure more than
  the page does.
- **[read, archive copy]**: As **[read]**, but the text came from a named
  fallback, not from the live page. The label names the service and the
  date of the copy, for example "Internet Archive copy, 2026-10-31". Also
  give the original URL and the snapshot URL. The live page can have
  changed since that date. Say so for a price, a deadline or a rule.
- **[estimate]**: The figure comes from memory, a conversion or your own
  reasoning. Tell how you got it.
- **[unverified]**: You could not open the source. If the task asks for the
  item, list it without figures. Do not remove a required item because its
  site is blocked.

## Part numbers and ratings

- Write a part number, an order code or a rating only from a source that
  you read. Give the URL and the date.
- If you could not read a source, leave the field blank and write
  "to verify". A blank field is better than a guess.

## Write the result

- Quote the caveats that the page gives: sale banners, "from" prices,
  proposed changes, dates of application.
- Record the URL and the date for each fact. For an archive copy, also
  the snapshot URL and the date of the copy.
- End with a **Sources** list of URLs.
- Add one line that names the sources that you could not open.
