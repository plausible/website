---
layout: post
title: Consent Mode and how GA4 fills missing data with behavioral modeling and
  modeled conversions
description: Google Consent Mode, why GA4 depends on modeled data, and how
  Plausible offers a simple, privacy friendly alternative with real insights.
slug: consent-mode-ga4-modeled-data
date: 2025-11-14T09:15:10.562Z
author: hricha-shandily
image: /uploads/blended-data-consent-mode-setting-in-ga4.png
image-alt: blended-data-consent-mode-setting-in-ga4
---
For a long time, website owners could collect as much data as they wanted without asking anyone. Nobody had to give consent, nobody questioned tracking, and tools like Google Analytics worked perfectly.

That time is gone. People say no to tracking, browsers block cookies, and privacy laws demand real consent. When a visitor says no to analytics cookies, GA4 loses the identifiers it relies on to connect one page visit to the next. To help patch this loss, Google created something called the Consent Mode.

Let’s break down what it is, why Google introduced it, what happens behind the scenes, and how Plausible takes a very different approach where you don't have to lose data in the first place.

1. Ordered list
{:toc}

{% include cta-box.html
  headline="Privacy-first analytics with no cookies and no consent banner required"
  link="/cookieless-web-analytics"
  link_text="How it works"
  secondary_link="/register"
  secondary_text="Start free trial"
%}

## What is Google Consent Mode?

When you implement a [cookie consent banner](https://plausible.io/blog/cookie-consent-banners) on your website, normally what you’d expect to happen is this: 

Consent given: *track*. Consent not given: *do not track*.

And because a major chunk of site visitors deny the cookie banners and do not like to give away their data, GA script gets blocked from loading on a site and in return, GA4 (and Google Ads) lose a lot of valuable data to show on their dashboards. In fact, about 50% of the data is [known to be lost](https://www.orbitmedia.com/blog/inaccurate-google-analytics-traffic-sources/) due to this very reason. You can estimate your own gap with our [cookie banner traffic loss calculator](/cookie-banner-traffic-loss-calculator).

Also, GA4 depends heavily on identifiers to build its reports. It tries to:

* connect sessions
* create user journeys
* map attribution
* link behaviour from web to app

All this breaks the moment cookies or identifiers disappear. If someone says no to tracking, GA4 loses the ability to understand who did what.

**Enter**: Consent Mode. Google designed the consent mode to help you reconstruct some of that lost data (through anonymized data collection and data modeling). Also, Google Ads cannot optimize well when conversions vanish. So Google built modeled conversions to fill the gaps.

Basically, Consent Mode is Google’s patch to keep the ecosystem running.

### How Consent Mode works?

Consent Mode is like the bridge between cookie banners and GA script. It helps your site or app tell GA script whether a user has agreed to cookies or tracking. So when someone gives or refuses consent, Google tags can accordingly change how they work.

There are two implementation options available: a “**basic**” mode where tags are blocked until consent is given. It’s simple in the sense that Google tags are completely blocked from firing when the user doesn’t consent. And if the user does consent, everything works normally.

And there’s an “**advanced**” mode where tags load with default denial, send limited “cookieless pings” and only send full measurement data when consent is granted. There’s no persistent analytics identifier in these pings, but there can still be information like a timestamp, user agent and referrer.

So GA4 cannot link one page to another. A single user moving around your site may appear as ten separate events.

The thing to note is that in advanced mode, saying no to cookies does not stop Google tags from firing. Some information still gets sent. Basic mode keeps the tags blocked when consent is denied. Google explains the difference [here](https://developers.google.com/tag-platform/security/concepts/consent-mode).

To explain: say a visitor rejects the tracking cookies through your consent banner. You'd think now no tracking would happen but actually, the google tag still fires, except that the tag dynamically adapts and anonymizes the customer data this time. 

Such anonymized data **plus** the patterns observed from people who *did* consent are used to estimate what the non-consenting users probably did. This is called behavioral modeling. Google also creates modeled conversions for Google Ads.

Consent Mode is a whole system that tries to rebuild the data GA4 couldn't exactly collect: by reconstructing, reinforcing the patterns of behaviour from people who did consent and browsed the website.

**Example**: Imagine you run an online store and 100 people click your Google Ads campaign. Only 60 of them give consent, so GA4 can fully track those users, and you see 5 real purchases from them. The remaining 40 users do not give consent, so in advanced mode, GA4 gets only those limited cookieless pings, without an identifier to connect each person’s activity.

Without modeling, your GA4 report would simply show 5 conversions and nothing from the 40 untracked users.

With Consent Mode modeling enabled, GA4 looks at how the consenting users behaved and uses that pattern to estimate what the non consenting users might have done. Based on the model, GA4 may decide that around 3 additional conversions likely happened among the 40 users who rejected tracking.

Your report now shows a total of 8 conversions instead of 5. The numbers here are just an example, of course. Google calls these [modeled key events](https://support.google.com/analytics/answer/10710245), which are combined with observed ones. This is separate from behavioral modeling, which estimates things like users and sessions. The final numbers look complete, but some of them were predicted rather than observed.

### Setting up Consent Mode

Google explains the full setup [here](https://support.google.com/google-ads/answer/10000067?hl=en&ref_topic=3119145&sjid=3231591900712849463-AP). If you go with advanced mode, the general process is:

1. Update the default consent state to “denied”
2. Load your tags with that default state, so they send only limited cookieless pings
3. When someone accepts, update the consent state to “granted”
4. GA4 and Ads start collecting full data again
5. If they reject, only pings are sent

It is not a plug and play feature. It requires Tag Manager configuration, banner integration, and usually some developer help.

If you want modeling to appear in your GA4 interface, you must switch your reporting identity to “Blended” from your settings.

This is where observed activity and estimates come together in your reports. Not every event count becomes a prediction, but metrics like user and session counts can include modeled data.

And you can’t just turn behavioral modeling on for any site. Google requires advanced mode and enough traffic to work with:

* at least one thousand daily events where analytics storage is denied for at least seven days
* at least one thousand daily users sending events with analytics storage granted on at least seven of the previous twenty eight days

Even meeting these numbers doesn’t guarantee that modeling will kick in. Small sites may simply not have enough data for Google to train the model.

#### The reality: you still lose data

Consent Mode is not a magic fix. Google is very clear that:

* Some data will always be missing
* Modeling does not fill everything
* Reports will still be incomplete

And if you export the raw data to BigQuery, the behavioral estimates don’t come with it. You can still get cookieless events from advanced mode, but without persistent analytics identifiers, you can’t follow someone’s activity in the same way.

It is only useful for basic things like:

* total event counts
* timestamps
* very simple aggregations

And you need SQL skills to work with it.

## Why Consent Mode creates a legal gray area

With advanced mode, the visitor says no to analytics cookies, but limited pings still go to Google. Those pings and the behaviour of people who said yes help Google estimate what’s missing. Basic mode doesn’t send those pings.

So Google has data to learn from, but it’s still estimating what it couldn’t observe in full. Legal experts highlight that predicting behaviour after a user rejects tracking can be problematic. It does not go with the spirit of privacy-friendliness. This is why Consent Mode is seen as a gray area instead of a clear privacy solution.

Some might argue that such data doesn’t go with personally identifiable information like complete IP Addresses (semi-anonymized IP Addresses still register), so it should be okay.

But site owners are still sending some sort of data about the user (while the user thought you weren’t) to Google servers before actually anonymizing it, processing it and modeling it. The thing is: We can never know how that data is really processed by the servers, before being anonymized. Since Google is a closed-source and proprietary entity, there’s no way to find out either.

A complete nightmare for a company if found indulging in such practices, usually without even being fully aware of it.

## What this means for your GA4 reports

To put it plainly:

* Your reports may look complete, but parts of them are *guesses*
* You need to check which reports include estimates
* Understanding your own data gets harder
* Debugging becomes a challenge
* BigQuery exports can be confusing 

Many businesses look at their reports and do not realize how much is modeled.

…plus, you’ll still need to invest in legal consulting.

## Do I need Google Consent Mode?

This is the big question most website owners have, and the honest answer is: it depends on your setup and on what you expect from GA4. Here is the straightforward breakdown:

You **need**, or rather might want to explore, Google Consent Mode if:

* You use GA4 with cookies 
* You show a cookie banner
* You want GA4 to legally respect the visitor’s choice but want more data
* You want GA4 to fill the gaps with modeled data
* You rely on Google Ads and need modeled conversions

If your banner blocks GA4 when someone says no, GA4 gets no data from that visit. Consent Mode tells the tags what the visitor chose. Whether they still send those limited pings depends on whether you picked basic or advanced mode.

You **do not need** Consent Mode if: 

* You stop using GA4
* You use an analytics tool that does not rely on tracking identifiers
* You do not want modeled/inaccurate data in your reports
* You prefer simple, reliable, human readable analytics over predictive ones
* You are operating on a smaller scale
* You want to avoid dealing with consent banners, GTM settings, and the legal gray area

You still need to make sure your tags respect the visitor’s choice. But using GA4 doesn’t mean you have to use behavioral modeling. That part is optional, and your site needs to qualify for it anyway.

## GA4 is reconstructing data, not recovering it

This distinction matters. Recovery means the data existed and we got it back. Reconstruction means the data did not exist and we estimated it.

GA4 learns from the activity it can observe and estimates what’s missing. It doesn’t get back the exact steps each non-consenting visitor took.

You can check the data-quality icon to see when a report includes behavioral estimates, or switch away from Blended to hide them. Google explains how [here](https://support.google.com/analytics/answer/11161109). So there are ways to see when modeling is involved. What you still don’t get is a recovered record of what each non-consenting visitor actually did.

Plausible avoids this because it never needs to guess.

## Plausible as a privacy-first, accurate alternative to GA4

You do not need Consent Mode at all with Plausible because we do not rely on cookies, identifiers, or personal data in the first place. This changes everything about how analytics works in a privacy-first world.

### What you do not need with Plausible

With Plausible, you skip all the complexity that Consent Mode tries to solve:

* No consent banner required with Plausible, because we are [cookieless](/cookieless-web-analytics)
* No legal battles (although please check it with your legal advisor for your specific case) because we're [privacy-friendly by design](https://plausible.io/privacy-focused-web-analytics)
* No reconstructed or stitched sessions
* No modeled behaviour
* No hidden guesses in reports
* No BigQuery
* No machine learning

The numbers you see in your dashboard are based entirely on real events and [trustworthy, accurate analytics](https://plausible.io/most-accurate-web-analytics).

### What GA4 still cannot rebuild even with modeling

Google can estimate things like user counts, sessions and attribution. It can also use modeling in path and funnel explorations. But none of that brings back the exact journey of each visitor who said no.

With Plausible, you don’t need cookies or persistent identifiers to measure website activity in the first place. So there’s no consent-related gap for a model to try to fill.

### The complexity you avoid by choosing Plausible

Consent Mode is a workaround that creates a long chain of technical requirements. When you [switch to Plausible](https://plausible.io/migrate-from-google-analytics), you skip all of this:

| **With GA4 + Consent Mode**                      | **With Plausible**                |
| ------------------------------------------------ | --------------------------------- |
| Default consent state set before Google tags run | No banner needed in most cases    |
| Scripts must wait for the correct consent state  | Scripts load normally             |
| GTM requires special configuration               | No GTM dependency                 |
| Reporting identity must be set to Blended        | No reporting identities to manage |
| Google modeling thresholds must be reached       | No modeling required              |
| BigQuery exports vary depending on consent       | No BigQuery setup needed          |
| GA4, Ads, and Tag Manager must stay in sync      | Nothing to sync                   |

Instead of adding more layers to fix a broken tracking model, Plausible works cleanly with how the modern web operates.

We have created Plausible to be a simpler, accurate, privacy-friendly alt. to Google Analytics. You can take a look at the [full comparison here](https://plausible.io/vs-google-analytics) and start a [free trial here](https://plausible.io/register).