---
title: "LinkedIn, Facebook and X Post Image Sizes"
description: "Use 1080×1350 for a portrait post on LinkedIn, Facebook and X. Compare square, landscape and link preview sizes, with file limits and crop rules."
date: "2027-01-25"
author: "LinkGlimpse Team"
category: "Reference"
tags: ["linkedin post image size", "facebook post image size", "twitter image size", "x post image size", "social media image sizes"]
readTime: "6 min read"
image: "/images/blog/linkedin-facebook-x-post-image-sizes/hero.jpg"
---

**If you want one image for LinkedIn, Facebook, and X, make it 1080×1350 pixels (4:5).** It fits the ratios LinkedIn and X display without cropping, matches the shape Meta recommends for Facebook feed ads, and fills more of a phone screen than a landscape image.

Sharing a link instead of uploading a picture? You need a different size: **1200×630**. Check what your link will show with the free **[social media preview checker](/)**.

## Post Image Sizes at a Glance

| Format | LinkedIn | Facebook | X |
| --- | --- | --- | --- |
| Portrait | 1080×1350 (4:5) | 1080×1350 (4:5) | 1080×1350 (4:5) |
| Square | 1080×1080 | 1080×1080 | 1080×1080 |
| Landscape | 1200×627 | 1200×630 | 1200×675 |
| Link preview | 1200×627 | 1200×630 | 1200×600 |
| Tallest ratio shown in full | 4:5 | Not published for ordinary posts | 3:4 |
| Photo file limit | 5 MB | 30 MB (ad specification) | 5 MB |

The pixel sizes are practical exports that fit each platform's rules. The ratios and limits come from the platforms' own help pages, listed at the end.

**Keep the file under 5 MB** and you can use the same export everywhere.

## LinkedIn Post Image Size

LinkedIn recommends photos **1080 pixels wide**, with a minimum of 552×276. It accepts ratios from **3:1 to 4:5**, so 1080×1350 is the tallest image you can post without cropping. Anything taller is centered and cropped.

- **Best default:** 1080×1350
- **File limit:** 5 MB
- **Photos per post:** up to 20

In a multi-photo post, the first image decides the layout. A landscape first image sits on top with the others below. A portrait or square one goes on the left with the others stacked beside it. Images in the second row may be cropped, so put the most important one first.

LinkedIn does not let you replace or resize a photo after posting, so check the crop before you publish.

## Facebook Post Image Size

Meta publishes detailed sizes for ads and link previews, but we could not find an official pixel size for an ordinary photo post. The closest guide is its **Facebook Feed image ad** specification:

- **Recommended ratio:** 4:5
- **Recommended resolution:** 1440×1800
- **Minimum:** 600×750 at 4:5
- **File types:** JPG or PNG
- **File limit:** 30 MB

1080×1350 has the same 4:5 shape in a lighter file. Export at 1440×1800 if the same design will also run as an ad.

## X (Twitter) Post Image Size

When you post a single photo, X shows ratios **between 2:1 and 3:4** in full. That gives you more height than LinkedIn:

- **Tallest without cropping:** 1080×1440 (3:4)
- **Best shared default:** 1080×1350 (4:5)
- **Landscape:** 1200×675 (16:9)
- **File limit:** 5 MB for photos
- **Formats:** JPEG, PNG, and GIF
- **Photos per post:** 1 to 4

The 2:1 to 3:4 rule applies to single photos. With several, X arranges them in a grid, so keep the important part of each one near the center.

## Post Image or Link Preview?

This is where most sizing mistakes happen:

- **Post image:** you upload a file. You choose the shape, and portrait usually works best.
- **Link preview:** you paste a URL. The platform reads the page's `og:image` tag and shows a landscape card.

Do not reuse a 1080×1350 portrait as your `og:image`. A landscape card will crop it heavily, often through the headline.

```html
<meta property="og:image" content="https://example.com/card-1200x630.jpg" />
<meta property="og:image:width" content="1200" />
<meta property="og:image:height" content="630" />
<meta name="twitter:card" content="summary_large_image" />
```

For link previews, see the **[Open Graph image size guide](/blog/open-graph-image-size)** and the **[Twitter Card guide](/blog/twitter-cards-optimization)**.

## A Two-File Workflow

You can cover all three platforms with two exports:

1. **1080×1350** for images you upload to a post.
2. **1200×630** for the page you link to.

Design the portrait first. Keep the headline and subject inside the central 1080×1080 square, so you can also crop a square version without redesigning it.

Before posting:

- View the image on a phone, not only on a large monitor.
- Check that small text is readable without zooming.
- Add alt text on each platform.
- Export photographs as JPG, and graphics with text as PNG.

## Post Image Size FAQ

### Is 1080×1080 still a good size?

Yes. It fits all three platforms' rules. A 4:5 portrait simply takes up more height in the feed.

### Can I post a 9:16 image?

It is taller than LinkedIn and X show in full for a single photo, so expect cropping. Keep 9:16 for stories and vertical video.

### Why does my image look blurry after uploading?

The source may be too small, or the platform may have compressed it. Start with at least 1080 pixels of width and avoid re-saving the same JPG several times.

### Why does my link show the wrong image?

The platform is reading your page's tags, or an older cached version of them. See the guides for **[LinkedIn](/blog/linkedin-link-preview-not-updating)**, **[Facebook](/blog/facebook-link-preview-wrong)**, and **[X](/blog/twitter-card-preview-not-showing)**.

## Sources

Specifications checked on December 26, 2026:

- [LinkedIn: Share photos](https://www.linkedin.com/help/linkedin/answer/a527229)
- [LinkedIn: Page image specifications](https://www.linkedin.com/help/linkedin/answer/a563309)
- [Meta Ads Guide: Facebook Feed image](https://www.facebook.com/business/ads-guide/update/image/facebook-feed)
- [Meta: Images in link shares](https://developers.facebook.com/docs/sharing/webmasters/images/)
- [X: Post photos or GIFs](https://help.x.com/en/using-x/posting-gifs-and-pictures)

Posting a link next? **[Preview it on every platform](/)** first.
