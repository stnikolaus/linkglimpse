---
title: "Open Graph Image Size: Dimensions, Ratio and Safe Areas"
description: "Use a 1200×630 Open Graph image under 600 KB. See the published limits for Facebook, LinkedIn, X, WhatsApp, Discord and iMessage, plus a safe-area template."
date: "2026-08-03"
updated: "2026-12-26"
author: "LinkGlimpse Team"
category: "Reference"
tags: ["open graph image size", "og image size", "og image dimensions", "aspect ratio", "open graph"]
readTime: "8 min read"
image: "/images/blog/open-graph-image-size/hero.jpg"
featured: true
---

**The best Open Graph image size is 1200×630 pixels, an aspect ratio of about 1.91:1.** Save it as a JPEG or PNG and keep it under 600 KB, and one file meets the published limits of every platform in the table below.

Already have an image? Run the page through the **[Open Graph Checker](/open-graph-checker)** to see the image URL, response type, file size, and detectable dimensions.

## Open Graph Image Size by Platform

| Platform | Recommended | Minimum | File limit | Worth knowing |
| --- | --- | --- | --- | --- |
| Facebook | 1200×630 | 200×200 | 8 MB | Below 600×315 the image displays much smaller. |
| LinkedIn | 1200×627 | See note below | 5 MB | Narrow images become a small thumbnail. |
| X, large card | 2:1 ratio | 300×157 | 5 MB | A 1200×630 image loses about 15 pixels at the top and bottom. |
| X, summary card | 1:1 ratio | 144×144 | 5 MB | The image is cropped to a square. |
| WhatsApp | 300 px wide or more | 300 px wide | 600 KB | The ratio must be 4:1 or narrower. |
| iMessage | 900 px wide or more | 150 px wide | 10 MB for all assets | Narrower images may be ignored or shown as icons. |
| Discord | 1200×630 in its example | Not published | Not published | Needs `summary_large_image` for the large layout. |
| Slack | Not published | Not published | Not published | Reads Open Graph and Twitter Card tags. |

**LinkedIn note:** its help pages disagree. One lists 1200×627 as the minimum and says images under 401 pixels wide become thumbnails. Another puts the thumbnail threshold at 200 pixels. A 1200-pixel-wide image avoids the question.

**X note:** X has removed its card documentation. These figures come from the last archived version, from January 2025.

## Why 600 KB Is the Limit to Remember

Facebook accepts 8 MB, and LinkedIn and X accept 5 MB, so it is easy to assume a 2 MB PNG is fine. WhatsApp asks for less than 600 KB. An image can therefore look perfect on LinkedIn and still be missing or reduced in a WhatsApp chat.

If a PNG is too heavy, export it as a JPEG at around 80–85% quality. For photographs, that usually solves the problem without a visible difference.

## Use a Safe Area

Platforms crop the same file in different ways. For a 1200×630 image:

- **A 2:1 crop** keeps 1200×600, removing 15 pixels from the top and bottom.
- **A square crop** keeps the central 630×630, removing 285 pixels from each side.

Anything inside the **central 630×600 pixels** survives both. Put the logo, face, or key words there, and treat the sides as background.

![Safe-area template for a 1200×630 Open Graph image, showing the 2:1 crop and the central 630×600 area that survives a square crop](/images/blog/open-graph-image-size/safe-area-template.png)

Download the template as an **[SVG](/images/blog/open-graph-image-size/safe-area-template.svg)** or **[PNG](/images/blog/open-graph-image-size/safe-area-template.png)**, place it as the top layer in your design tool, and hide it before exporting.

Then preview your image at 400 pixels wide. If the message disappears, use fewer and larger words.

## Declare the Real Dimensions

Add image metadata that matches the file:

```html
<meta property="og:image" content="https://example.com/social-card.jpg" />
<meta property="og:image:type" content="image/jpeg" />
<meta property="og:image:width" content="1200" />
<meta property="og:image:height" content="630" />
<meta property="og:image:alt" content="Concise description of the image" />
<meta name="twitter:card" content="summary_large_image" />
```

The width and height have a practical effect. Facebook uses them to render the image the first time someone shares the page, instead of waiting to download and process it. Discord otherwise fetches the image to measure it.

Update these values whenever your image pipeline changes the output.

## Choose a Format

- **JPEG** suits photographs and gives small files.
- **PNG** suits flat graphics, screenshots, and sharp text. Compress it.
- **WebP** is supported by Discord and was listed in X's card documentation. Test it on the other platforms you care about, or use JPEG.
- **SVG** is not a safe choice. X's documentation excluded it, and it is not on Discord's list of supported formats.

## Make Sure Crawlers Can Fetch the Image

A correctly sized image still fails if the platform cannot download it. Avoid:

- Relative image URLs
- Signed URLs that expire
- Login, cookie, or hotlink restrictions
- Long redirect chains
- Image generators that are slow on the first request
- Error pages returned with a 200 status

## Replacing an Existing Image

Facebook caches images by URL. If you overwrite `social-card.jpg` with a new design, the old one can keep appearing. Upload the new file under a new name, update `og:image`, and leave the old file in place for posts that already use it.

## One Image or Several?

For most sites, one 1200×630 image is enough. Add a separate X image only when the 15-pixel trim affects your design:

```html
<meta property="og:image" content="https://example.com/card-1200x630.jpg" />
<meta name="twitter:card" content="summary_large_image" />
<meta name="twitter:image" content="https://example.com/card-1200x600.jpg" />
```

For card types and complete examples, see the **[Twitter Card guide](/blog/twitter-cards-optimization)**.

## Open Graph Image Size FAQ

### Is 1200×630 the same as 1200×627?

For practical purposes, yes. LinkedIn recommends 1200×627 and Facebook recommends 1200×630. The three-pixel difference is not worth a second file.

### Can I use a square Open Graph image?

You can, but large landscape cards may crop it or display it smaller. Use a square only when you want a compact card, such as X's `summary` type.

### Should I make the image 2400×1260 for sharper screens?

It keeps the same ratio, so it works, but the file is heavier. Facebook already recommends at least 1200×630 for high-resolution devices.

### Why is my image the right size but still missing?

The usual causes are a blocked request, a relative URL, or an old cached version. Follow the **[og:image troubleshooting guide](/blog/open-graph-image-not-showing)**.

## Sources

Specifications checked on December 26, 2026:

- [Meta: Images in link shares](https://developers.facebook.com/docs/sharing/webmasters/images/)
- [LinkedIn: Make your website shareable](https://www.linkedin.com/help/linkedin/answer/a521928) and [Page image specifications](https://www.linkedin.com/help/linkedin/answer/a563309)
- [X: Summary card with large image, archived January 2025](https://web.archive.org/web/20250120032002/https://developer.x.com/en/docs/x-for-websites/cards/overview/summary-card-with-large-image)
- [WhatsApp: Link previews](https://developers.facebook.com/documentation/business-messaging/whatsapp/link-previews/)
- [Apple: Create rich previews for Messages](https://developer.apple.com/documentation/technotes/tn3156-create-rich-previews-for-messages)
- [Discord: Link previews](https://docs.discord.com/developers/link-previews/overview)
- [Slack: Unfurling links in messages](https://docs.slack.dev/messaging/unfurling-links-in-messages/)

Ready to test? Check your page with the **[OG image checker](/open-graph-checker)**.
