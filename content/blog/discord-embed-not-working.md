---
title: "Discord Embed Not Working? Find and Fix the Cause"
description: "Fix a missing Discord link preview. Check your chat settings and Embed Links permission, then the page's tags, image, response and 30-minute cache."
date: "2027-02-09"
author: "LinkGlimpse Team"
category: "Troubleshooting"
tags: ["discord embed not working", "discord link preview", "discord embed", "open graph", "debugging"]
readTime: "7 min read"
image: "/images/blog/discord-embed-not-working/hero.jpg"
---

**When a Discord embed is not working, first find out whether the problem is Discord or the website.** Paste a link that normally shows a preview, such as a well-known news article, into the same channel.

- **No link shows a preview:** it is a Discord setting or permission. Start with the next section.
- **Only one website fails:** the page is the problem. Skip to "Fixes for Website Owners" below.
- **The preview appears but is out of date:** it is probably the cache. Discord keeps previews for about 30 minutes.

## Fixes for Discord Users

### 1. Turn link previews on

Open **User Settings** and find the chat settings. Make sure the option to show embeds and preview website links is enabled. It only changes what *you* see, so if other people can see the preview and you cannot, look here first.

### 2. Check the Embed Links permission

On a server, your role needs the **Embed Links** permission. Without it you can still post a link, but no preview appears.

A channel can override the server's role settings. If previews work in one channel and not in another, ask a moderator to check that channel's permissions.

### 3. Check how the link was posted

- Remove any angle brackets. Writing `<https://example.com>` hides the preview.
- Use the full address, including `https://`.
- Post fewer links. Discord previews at most five links per message.

### 4. Try the link in a direct message

If it works in a direct message but not on the server, the cause is a server permission or rule. If it fails in both, the website is the more likely cause.

## Fixes for Website Owners

Discord requests your page once and reads the tags in the HTML. Two tools show you what it finds:

- **[Open Graph Checker](/open-graph-checker)** shows your tags, image response, and redirects.
- **[Discord's Embed Debugger](https://discord.com/developers/embeds)** shows which tags Discord picked up and which layout it chose.

### 5. Add the basic tags

```html
<meta property="og:site_name" content="Example" />
<meta property="og:title" content="A specific page title" />
<meta property="og:description" content="What the reader will find." />
<meta property="og:image" content="https://example.com/card-1200x630.jpg" />
<meta property="og:image:width" content="1200" />
<meta property="og:image:height" content="630" />
<meta name="twitter:card" content="summary_large_image" />
<meta name="theme-color" content="#5865F2" />
```

`theme-color` sets the accent color on the embed. It must be a six- or eight-digit hex value, so a color name or `#58F` will not work.

### 6. Put the tags in the server's HTML

Discord does not run JavaScript. If a single-page app adds its tags after loading, Discord never sees them. Use **View Page Source**, not the browser inspector, and search for `og:title`. If it is missing there, render the tags on the server.

### 7. Return a page Discord can read

Discord's documentation says a page must meet all of these conditions:

| Requirement | Limit |
| --- | --- |
| Status code | 2xx |
| Content type | `text/html` or `application/xhtml+xml` |
| Redirects | 5 at most |
| Total time, including measuring images | 10 seconds |
| Data returned | 50 MB at most |

A page that works in your browser can still fail here. Bot protection, a login wall, or a slow first response are common reasons. Check your firewall logs for blocked requests around the time you posted the link.

### 8. Look for a value that is too long

Most sites never hit these limits, but the failure is confusing because the **whole preview disappears**:

| Field | Limit | If you exceed it |
| --- | --- | --- |
| `og:site_name` | 256 characters | No preview |
| Image alt text | 4,096 characters | No preview |
| Any URL | 2,048 characters | No preview |
| Title | 70 bytes | Trimmed |
| Description | 350 bytes | Trimmed |

Long signed image URLs are worth checking against the 2,048-character limit. Titles are measured in bytes, so accented letters, emoji, and non-Latin scripts use up the space faster.

### 9. Fix a missing or small image

- **Small image:** add `twitter:card` with the value `summary_large_image`. Without it, Discord shows a small one.
- **No image:** use PNG, JPG, GIF, WebP, or AVIF. SVG is not on Discord's supported list.
- **Slow image:** declare the width and height, so Discord does not have to fetch the image to measure it.
- **Several images:** two or more `og:image` tags create a gallery of up to four.

See the **[Open Graph image size guide](/blog/open-graph-image-size)** for dimensions that work elsewhere too.

### 10. Get past the cache

Discord caches previews for about 30 minutes. During that time, sharing the same URL shows the old card, even if you have fixed the page.

To test a fix immediately, add a new query string:

```text
https://example.com/page?v=2
```

If the new address shows the right preview, your fix works. Wait for the cache to expire before sharing the normal URL.

## Discord Embed FAQ

### Why do X (Twitter) links not embed in Discord?

The preview depends on what X returns to Discord, and you cannot change that from your side. If other websites preview normally in the same channel, your settings are fine.

### Why does the embed work in one server but not another?

The most likely reason is a different Embed Links permission, either on your role or on that channel.

### Does Discord use Open Graph or Twitter tags?

Both. It reads the title, description, and image from either set. It also uses `twitter:card` to decide whether the image is large.

### Can I refresh an embed that was already posted?

Fix the page, then post the link again after about 30 minutes or with a new query string.

### Can I control the preview further?

Yes. Discord offers [Component Embeds](https://docs.discord.com/developers/link-previews/component-embeds) for sites that want a custom layout. Fix the basic tags first, because other platforms rely on them.

## Sources

Checked on December 26, 2026:

- [Discord: Link previews](https://docs.discord.com/developers/link-previews/overview)
- [Discord: Permissions](https://discord.com/community/permissions-on-discord-discord)

Image still missing on other platforms? Follow the **[og:image troubleshooting guide](/blog/open-graph-image-not-showing)**, or run the page through the **[Open Graph Checker](/open-graph-checker)**.
