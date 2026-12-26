---
title: "Twitter Card Size: Image Dimensions, Ratio and Limits"
description: "Use 1200×600 for a large Twitter Card and a square image for a summary card. See minimums, file limits, crop behavior and the tags X needs."
date: "2027-01-10"
author: "LinkGlimpse Team"
category: "Reference"
tags: ["twitter card size", "twitter card image size", "x card dimensions", "summary_large_image", "twitter image size"]
readTime: "5 min read"
image: "/images/blog/twitter-card-size/hero.jpg"
---

**For a large Twitter Card, use a 1200×600 pixel image (2:1). For a small summary card, use a square image such as 600×600.** Keep either one under 5 MB.

If you want one image for X, Facebook, and LinkedIn, use 1200×630. X trims about 15 pixels from the top and bottom, which is harmless if nothing important sits at the edge.

To see what your page currently sends, run it through the **[Twitter Card Validator](/twitter-card-validator)**.

## Twitter Card Sizes at a Glance

| Card type | Ratio | Minimum | Maximum | Good default |
| --- | --- | --- | --- | --- |
| `summary_large_image` | 2:1 | 300×157 | 4096×4096 | 1200×600 |
| `summary` | 1:1 | 144×144 | 4096×4096 | 600×600 |

Both card types share the same file rules:

- **File size:** less than 5 MB
- **Formats:** JPG, PNG, WebP, and GIF
- **Animated GIFs:** only the first frame is used
- **SVG:** not supported

The "good default" column is our recommendation. The other figures come from X's own card documentation, which X has since taken down: the old pages now redirect to its general developer site. We used the last archived copies, from January 2025, so treat the limits as the best available reference rather than a current guarantee.

## 1200×600 or 1200×630?

| Your situation | Use |
| --- | --- |
| One image for every platform | 1200×630 in `og:image` |
| X matters most, or your design has text near the edges | 1200×600 in `twitter:image` |
| You need both | Set `og:image` and `twitter:image` separately |

A 1200×630 image is slightly taller than 2:1. Cropped to 2:1 it becomes 1200×600, losing 15 pixels at the top and 15 at the bottom. Only designs with a border, or text tight against those edges, will show it.

You may also see 1200×675 recommended. That is 16:9, which suits photos uploaded directly to a post. As a card image it loses 75 pixels of height when cropped to 2:1.

## Which Card Type Should You Use?

Use **`summary_large_image`** when the image helps sell the click: articles, product pages, landing pages, and reports.

Use **`summary`** when the image is only an identifier, such as a logo, an app icon, or an author photo. It is cropped to a square, so a landscape image will lose its sides. A 1200×630 image keeps only the central 630×630 pixels.

## The Tags X Needs

The image size has no effect if the card type is wrong. For a large card:

```html
<meta name="twitter:card" content="summary_large_image" />
<meta name="twitter:title" content="A specific title for this page" />
<meta name="twitter:image" content="https://example.com/card-1200x600.jpg" />
<meta name="twitter:image:alt" content="Description of the image" />
```

For a small card, change the type and use a square image:

```html
<meta name="twitter:card" content="summary" />
<meta name="twitter:title" content="A specific title for this page" />
<meta name="twitter:image" content="https://example.com/card-600x600.jpg" />
```

Alt text can be up to 420 characters. For complete examples, including Next.js, see **[Twitter Card tags and types](/blog/twitter-cards-optimization)**.

## Design for the Crop

- Keep faces, logos, and text away from all four edges.
- Use a few large words. Most people see the card on a phone.
- Avoid placing key text along the bottom, where the app may overlay the page title.
- Do not repeat the headline word for word in the image.
- Check the design at around 400 pixels wide before publishing.

## Why Is My Twitter Card Image the Wrong Size?

| What you see | Likely cause | Fix |
| --- | --- | --- |
| Small thumbnail instead of a large image | `twitter:card` is `summary` | Set it to `summary_large_image`. |
| Edges cut off | The image is taller than 2:1 | Export at 1200×600 or move content inward. |
| Blurry image | The source is too small | Use an image at least 1200 pixels wide. |
| No image | Blocked, too large, or an unsupported format | Use a public JPG or PNG under 5 MB. |
| Old image | X is showing a cached version | Publish the new image under a new file name. |

If the card is missing altogether, work through **[Twitter Card preview not showing](/blog/twitter-card-preview-not-showing)**.

## Twitter Card Size FAQ

### What size is a Twitter Card in 2027?

The working answer is still 1200×600 for a large card and a square image for a summary card. X has not replaced its removed card documentation with new dimensions that we could find.

### Is a Twitter Card the same as a post image?

No. A card is created from a link and uses the page's tags. A post image is a picture you upload, and it can be taller.

### Can X use my Open Graph image?

Yes. If `twitter:image` is missing, X can use `og:image`. You should still set `twitter:card`, because Open Graph has no equivalent tag.

### Can I use WebP?

X's documentation listed WebP as supported. If you share the same image on many platforms, JPG remains the most cautious choice.

## Sources

Specifications checked on December 26, 2026:

- [X: Summary card with large image, archived January 2025](https://web.archive.org/web/20250120032002/https://developer.x.com/en/docs/x-for-websites/cards/overview/summary-card-with-large-image)
- [X: Summary card, archived January 2025](https://web.archive.org/web/20250107211007/https://developer.x.com/en/docs/x-for-websites/cards/overview/summary)

Test your own page with the **[Twitter Card Validator](/twitter-card-validator)**, or compare other platforms in the **[Open Graph image size guide](/blog/open-graph-image-size)**.
