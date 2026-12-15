---
layout: post
title: "QR code tracking: Measure visits and conversions with Plausible"
description: "Track QR code traffic in Plausible with UTM links. See when a dedicated page is enough, compare printed placements and measure bookings or signups."
slug: qr-code-tracking
date: 2026-12-03T08:00:00.000Z
author: hricha-shandily
cta_box: false
image: /uploads/qr-code-tracking-plausible-dashboard.png
image-alt: "Plausible dashboard showing the coffee-tasting QR campaign, its entry page and Tasting booked conversions"
---

You've put a QR code on a flyer. Now you want to know how many visitors it brought to your website and whether any booked, signed up or bought something.

In [Plausible](/), you can easily do that with a tagged destination link. When someone opens it, their visit carries your campaign labels. Click the campaign name in your dashboard to see its traffic, the pages people visited, goal conversions and more.

We'll use a coffee tasting as an example: a QR code on a flyer opens the booking page, and you want to see whether those flyers brought bookings. First, let's look at when a dedicated page is enough and when tagging the link helps.

1. Ordered list
{:toc}

## How does QR code tracking work?

A QR code can contain a website address. When someone scans it and opens the link, they visit that address in their browser.

Plausible records the visit when the website loads and its tracking runs. A camera scan that never opens the page won't appear in your dashboard. The question is how to distinguish those visits from your other traffic.

### When a dedicated landing page is enough

Suppose your flyer points to `/tasting-flyer`, and that QR code is the only place you share the address. In Plausible, open **Entry Pages** and click `/tasting-flyer`. The dashboard shows the [visits that started on that page](/docs/top-pages) and any goals those visitors completed. That can be enough to assess a single flyer campaign.

You're inferring the source from where you shared the page. The QR code itself doesn't automatically identify the flyer as a source, so untagged visits may still appear as **Direct / None**.

That inference becomes less reliable if someone shares the address, another page links to it or it appears in search results. If you print the same code on several flyers or posters, the page also can't tell you which placement brought the visit.

### When UTM tags help

[UTM parameters](/blog/utm-tracking-tags) add source and campaign labels to the destination link. They let you send people to an existing booking page while separating the QR campaign from search, email and other traffic to that page. You can also give each printed placement its own label without creating a different landing page for each one.

UTMs identify the tagged link used to arrive. If someone shares that link, the labels travel with it, so they aren't proof of a physical scan.

That's the approach we'll set up below: **tag your link, create the QR code and check the campaign in Plausible.** There's no special QR tracking script or separate event to configure just to count arriving visits.

## Before you start: add Plausible to your website

New to Plausible? [Start a 30-day free trial](/register), with no credit card required, and add your website. Plausible gives you a small tracking snippet to place in your site's `<head>` section. Add it site-wide so it can record both the landing visit and what happens on the following pages.

You can [copy the snippet into your site header](/docs/plausible-script) or use an [integration for your website builder](/docs/integration-guides).

That's the website setup. You don't need to install anything on the QR code itself. If Plausible is already running on your site, you can go straight to the tagged link below.

## 1. Create a tagged destination link

Choose the page you want people to reach. For the coffee tasting, that's the booking page rather than the homepage:

```text
https://example.com/tasting
```

Open our free [UTM builder](/utm-builder), enter the address and add these values:

| Field | Example value | What it tells you |
| --- | --- | --- |
| UTM Source | `flyer` | Which material brought the visitor |
| UTM Medium | `qr` | How they reached the website |
| UTM Campaign | `coffee-tasting` | Which promotion the link belongs to |

The resulting link looks like this:

```text
https://example.com/tasting?utm_source=flyer&utm_medium=qr&utm_campaign=coffee-tasting
```

Those names are yours to choose. Keep them lowercase and consistent so `coffee-tasting` and `Coffee-Tasting` don't become separate rows in your campaign report. Use the [UTM checker](/utm-checker) if you already have a tagged link and want to check it.

## 2. Turn the link into a QR code

Paste the **complete tagged link** into a QR code generator, such as [Adobe Express's free static QR generator](https://www.adobe.com/express/feature/image/qr-code-generator), and download the code for your flyer. If you only paste `https://example.com/tasting`, the campaign labels won't be included.

A static QR code that contains the full destination link is enough for this setup. With Plausible already on your site, there's no additional tracking code to install for the QR campaign.

### Already using a QR code service?

You can use it with Plausible. A dynamic QR service, such as Bitly, sends visitors through a redirect. It can help you change the destination after printing and report activity at that redirect. Plausible shows what happens after visitors reach your website, including goal conversions.

Put the tagged link in the service's **destination URL** field. If it has a UTM builder, you can enter the same source, medium and campaign values there instead. [Bitly supports adding UTMs to QR destinations](https://support.bitly.com/hc/en-us/articles/230632067-What-are-UTM-parameters). Either way, scan the finished code and check that those parameters reach your website.

There's no separate Plausible integration to connect. Use a QR service if you need its code management features; a static code and tagged link are enough for the website reporting in this guide.

### Test it before printing

Scan the actual QR code with your phone and open the link. Check that:

* The right page opens and works well on a phone.
* The final address still contains your UTM parameters, including after any redirects.
* Your test visit appears under **Campaigns** in Plausible.

For a reliable attribution test, use a device and network combination that hasn't visited your site in the past 30 minutes, such as a phone on mobile data. Plausible keeps the original source for an active session, so opening a private window may not be enough. See our [UTM troubleshooting notes](/docs/troubleshoot-integration#utm-parameters-not-appearing-in-campaigns).

Once it works, print a sample at the intended size and check that the code is still easy to scan.

## 3. Open the campaign in Plausible

After people start visiting, open your website's Plausible dashboard and choose the campaign's date range.

In **Campaigns**, select **UTM Campaign** and click `coffee-tasting`.

That click filters the dashboard to the campaign. You can see how many visitors it brought, which pages they viewed and which devices they used. You can also check whether they completed any of your goals. There's no separate QR report to build.

If you use `utm_medium=qr` consistently, you can select `qr` under **UTM Medium** to see traffic from all your QR campaigns together. Our [campaign reporting documentation](/docs/top-referrers#campaigns) explains the available views.

## See whether visitors booked, signed up or bought something

Traffic tells you that the flyer brought people to your site. A [goal](/docs/goal-conversions) tells you whether they did what you hoped.

For the coffee tasting, suppose a successful booking takes visitors to `/booking-confirmed`. You can measure visits to that page without writing any code:

1. Open your site's **Settings**, then **Goals**.
2. Click **+ Add goal** and choose **Pageview**.
3. Enter `/booking-confirmed` as the page path and give it a display name such as `Tasting booked`.
4. Click **Add goal**.

Use a confirmation page that visitors reach after completing the booking, and make sure Plausible runs there too. This [pageview goal](/docs/pageview-goals) measures people reaching that page; it doesn't verify the booking against your booking system.

With `coffee-tasting` selected in the dashboard, the **Goals** tab now shows the goal conversions and conversion rate for that campaign as they come in. You don't need to carry the UTM tags onto every link within your website.

Already tracking signups or purchases as goals? Use those. For a contact form without a confirmation page, Plausible also offers [automatic form submissions tracking](/docs/form-submissions-tracking). Enable it in your site settings and check the `Form: Submission` goal with your campaign filter applied.

Plausible attributes activity within the visit. It doesn't follow someone across devices or identify them when they return days later to book, so use the campaign report for the conversions it can observe.

## Compare different flyers or placements

You might distribute the same flyer at your café counter and at a market stall. Give each placement its own tagged link and QR code by adding **UTM Content**:

| Placement | UTM Source | UTM Medium | UTM Campaign | UTM Content |
| --- | --- | --- | --- | --- |
| Café counter | `flyer` | `qr` | `coffee-tasting` | `cafe-counter` |
| Market stall | `flyer` | `qr` | `coffee-tasting` | `market-stall` |

For example, the café counter link becomes:

```text
https://example.com/tasting?utm_source=flyer&utm_medium=qr&utm_campaign=coffee-tasting&utm_content=cafe-counter
```

Keep the campaign filter applied, then open **UTM Content** in **Campaigns** and select a placement. The rest of the dashboard follows, including the goal conversions.

Suppose, in a made-up example, the café counter brings 80 visitors and eight bookings, while the market stall brings 120 visitors and six bookings. The counter brought fewer visitors but more bookings. Compare the printing and distribution costs too before deciding where to put the next batch of flyers.

The same method works for posters, packaging, brochures or different flyer designs. Give each version a label before generating its code. If you print the same code everywhere, Plausible can't tell which copy someone scanned.

## A few things to know before your next campaign

### Can I track a QR code I've already printed?

If it points to a dedicated page that you only shared through that code, use **Entry Pages** to assess traffic to that page, with the limits explained above. If it points to a page used by other channels too, you can't reliably separate past QR visits without source information.

If the code uses a redirect you control, you can add UTM tags to its destination for future visits. Test that the tags reach the page where Plausible runs.

### Can I change the destination after printing?

A static QR code always contains the same address. If that address is a redirect you control, you can change where it sends visitors. Keep that address working for as long as the printed material is in circulation.

### Why don't my QR service's scan counts match Plausible?

A QR service may count requests to its redirect, while Plausible records activity after the website opens. Someone can abandon the visit before the page loads, or block the analytics request. Repeat scans and visits also aren't the same as [unique visitors](/docs/metrics-definitions#unique-visitors).

## Find out which printed campaigns deserve another run

You only need a tagged link and Plausible on the destination site to start measuring QR campaign traffic. Add a goal when you want to connect those visits to bookings, enquiries or sales.

Start with one campaign. Create the link in our [UTM builder](/utm-builder), turn it into a QR code and test it before printing. When the visits arrive, click the campaign name in Plausible. The traffic, pages and conversions are already in the same dashboard.

Plausible is a [simple](/simple-web-analytics), [privacy-friendly](/privacy-focused-web-analytics) alternative to Google Analytics. You get an easy-to-read dashboard without cookies or personal data collection, so you can measure your website and QR campaigns without adding complexity.