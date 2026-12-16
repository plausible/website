---
layout: post
title: Is Google Analytics illegal? Several European Data Protection Authorities
  say so
description: "Several European Data Protection Authorities ruled Google Analytics
  illegal due to EU-US data transfers. Here is why, what changed since and what
  it means for your website."
slug: google-analytics-illegal
date: 2023-07-06T05:06:21.605Z
last_modified_at: 2026-12-16
author: marko-saric
image: /uploads/is-google-analytics-illegal.png
image-alt: Is Google Analytics illegal?
---
Is Google Analytics illegal? Multiple European Data Protection Authorities have found it to be in violation of GDPR due to EU-US data transfers. Here is the full picture, including what changed with the EU-US Data Privacy Framework in 2023, and why that framework is now on shakier ground than ever after a June 2026 US Supreme Court ruling.

{% include cta-box.html
  headline="Privacy-first analytics with no cookies and no consent banner required"
  link="/cookieless-web-analytics"
  link_text="How it works"
  secondary_link="/register"
  secondary_text="Start free trial"
%}

1. Ordered list
{:toc}

## Google Analytics is illegal say European DPAs

Max Schrems and the Noyb team have [filed 101 complaints](https://noyb.eu/en/101-complaints-eu-us-transfers-filed) throughout Europe concerning sites using Google Analytics and Facebook Connect.

Austrian DPA was the first to decide that Google Analytics is illegal in January 2022. Similar decisions have since dropped in other EU member states including France, Italy, Denmark, Finland, Norway and Sweden. 

Google Analytics is illegal because [the CLOUD Act](https://en.wikipedia.org/wiki/CLOUD_Act) allows US authorities to demand personal data from Google, Facebook, Amazon and other US providers, even when they're operating (or hosting that data) in another jurisdiction such as the EU. 

Most websites use Google Analytics, Facebook Connect and/or other US-owned cloud services. There were similar recent cases concerning the use of [Stripe](https://noyb.eu/en/edps-sanctions-parliament-over-eu-us-data-transfers-google-and-stripe) and the use of [Cookiebot / Akamai](https://iapp.org/news/a/new-eu-data-blockage-as-german-court-would-ban-many-cookie-management-providers/). 

Here's the full overview of the different rulings by the European Data Protection Authorities.

### Austria: "The use of Google Analytics violates GDPR"

In January 2022, the Austrian Data Protection Authority decided that the use of Google Analytics [violates the GDPR](https://noyb.eu/en/austrian-dsb-eu-us-data-transfers-google-analytics-illegal) as it is "subject to surveillance by U.S. intelligence services and can be ordered to disclose data of European citizens to them". 

This was the first DPA decision regarding EEA-US data transfers and it's an exciting development for European privacy-first providers such as Plausible Analytics. According to the Noyb team, this decision is relevant for almost all European websites. 

You can read a more detailed [legal analysis here](https://gdprhub.eu/index.php?title=DSB_(Austria)_-_2021-0.586.257_(D155.027)).

### France: "The EU-US data transfer to Google Analytics is illegal"

**Update February 10th 2022:** The French Data Protection Authority CNIL has now ruled the same as the Austrian DPA. The EU-US data transfer to Google Analytics is illegal. CNIL has ordered the French websites to comply with the GDPR. [More details here](https://www.cnil.fr/en/use-google-analytics-and-data-transfers-united-states-cnil-orders-website-manageroperator-comply).

### Italy: "Unlawfulness of data transfers to the USA"

**Update June 23rd 2022:** Italian Data Protection Authority Garante has now agreed with Austrian and French DPAs: "The Italian SA wishes to draw the attention of all the Italian website operators, both public and private, to the unlawfulness of the data transfers to the USA as resulting from the use of GA". Garante has ordered Italian websites to comply with the GDPR. [Details here](https://www.garanteprivacy.it/home/docweb/-/docweb-display/docweb/9782874).

### Denmark: "Sites must stop using Google Analytics"

**Update September 21st 2022:** Danish Data Protection Authority Datatilsynet has now ruled Google Analytics as illegal as well recommending: "If it is not possible to implement effective supplementary measures, you must stop using the tool and, if necessary, find another tool that can provide web analytics and allows for compliance with data protection law, for example by not transferring personal data about visitors to “unsafe” third countries". [Details here](https://www.datatilsynet.dk/english/google-analytics/use-of-google-analytics-for-web-analytics).

### Finland: "GA and Google Tag Manager are in violation of privacy regulations"

**Update January 17th 2023:** Finnish Deputy Data Protection Ombudsman has also ruled that using Google Analytics and Google Tag Manager is in violation of privacy regulations. [Details here](https://tietosuoja.fi/-/apulaistietosuojavaltuutettu-antoi-huomautuksen-kirjastojen-aineistohakutietojen-valittymisesta-yhdysvaltalaisyritys-googlelle?languageId=en_US).

### Norway: "Google Analytics 4 does not correct the problems we have identified"

**Update March 6th 2023:** Norwegian Data Protection Authority Datatilsynet has now also ruled that Google Analytics is in violation of privacy regulations. They're now recommending Norwegian websites "to explore alternatives to Google Analytics". And they also added that "as far as we can see, [Google Analytics 4](https://plausible.io/blog/universal-google-analytics-is-dead) will not necessarily correct the problems we have just identified". [Details here](https://www.datatilsynet.no/aktuelt/aktuelle-nyheter-2023/varsel-om-vedtak-i-google-analytics-saken/).

### Sweden: "Companies must stop using Google Analytics"

**Update July 3rd 2023:** Swedish Authority for Privacy Protection (IMY) has issued the first major fine (€1 million) for using Google Analytics declaring "companies must stop using Google Analytics". [Details here](https://www.imy.se/en/news/companies-must-stop-using-google-analytics/).

### Update: The EU-US Data Privacy Framework

The same month as the Swedish fine, the EU adopted an adequacy decision for a new EU-US Data Privacy Framework (DPF), intended to provide a legal basis for EU-US data transfers after the Privacy Shield was invalidated. Google has since certified under the DPF.

However, the DPF does not resolve all the underlying concerns. The CLOUD Act, which allows US intelligence authorities to demand data from US companies regardless of where it is stored, remains in force. The DPF is being challenged in front of the Court of Justice of the EU by French MP Philippe Latombe, and that appeal is still pending.

**Update July 2026:** The DPF took its biggest hit yet, and it came from the US side. On June 29th 2026, the US Supreme Court ruled in Trump v. Slaughter that the president can fire FTC commissioners at will, [ending the FTC's independence](https://www.fieldfisher.com/en/locations/germany/insights/trump-v-slaughter-what-the-us-supreme-court). That matters because the European Commission's adequacy decision leans on the FTC being an independent privacy enforcer. Noyb counted [259 references to FTC independence](https://noyb.eu/en/us-supreme-court-just-blew-eu-us-data-transfers) in the decision.

The day after the ruling, Max Schrems and noyb sent a letter to the European Commission asking it to withdraw the adequacy decision, and announced they will file a challenge at the CJEU. This is the case people are already calling Schrems III. Schrems I killed Safe Harbor in 2015. Schrems II killed Privacy Shield in 2020. Both times, every website sending visitor data to US providers lost its legal basis overnight.

To be clear: the DPF is still in force today and the Commission has not suspended it. Using Google Analytics with a proper consent setup is not illegal in the EU right now. But its legal basis now depends on a framework whose core US safeguards a US court has invalidated, with two challenges heading to the EU's top court.

If you want certainty rather than waiting for the next court ruling, using a European-owned analytics tool that does not transfer data to the US removes the legal question entirely.

## Discuss Google Analytics and these specific rulings with your lawyer

Before these rulings, we've listed many reasons [why you should remove Google Analytics from your site](https://plausible.io/blog/remove-google-analytics). These rulings are just the cherry on top. We don't want to spread fear, uncertainty and doubt as a marketing technique. If you're targeting Europeans, you should consider how these rulings affect you and the US-owned services that you're using. 

We encourage you to discuss Google Analytics and these specific rulings with your lawyer to help you decide whether Google Analytics (Universal Analytics and Google Analytics 4) still allows you to fulfill the legal requirements that apply to you.

Plausible Analytics is incorporated, built and hosted in the EU with all visitor data exclusively processed on servers and cloud infrastructure owned and operated by European providers. If Google Analytics no longer allows you to fulfill the legal requirements that apply to you, do check us out.

Wondering what to do about it? Our [legal assessment on GDPR-compliant web analytics without consent](https://plausible.io/blog/legal-assessment-gdpr-eprivacy) is an independent breakdown by a data protection lawyer of how to run analytics without cookie banners, consent screens or the EU-US transfer question at all.

## Plausible Analytics is a genuine European Google Analytics alternative

If you are looking for a genuine EU alternative to Google Analytics, do give Plausible a chance. We're an independent and bootstrapped project incorporated in Estonia. Our team is based in Estonia, Germany and Belgium. All visitor data we collect is hosted in Germany on servers owned by a German company (Hetzner). We use a Slovenian-owned provider for our global CDN (Bunny).

Thousands of organizations have switched to Plausible, including brands like Oatly, Basecamp and Ghost, institutions like Harvard University and MongoDB, and government organizations like the UK, Scottish and Welsh governments. It is a [genuine Google Analytics alternative](https://plausible.io/vs-google-analytics) built for scale, serving sites with hundreds of millions of monthly visitors.

Plausible is an independent, bootstrapped project with {{ site.data.site.subscriber_count }} paying subscribers and {{ site.data.site.events_stored }} events stored.

We also feature a [Google Analytics import](https://plausible.io/docs/google-analytics-import) so you can import your historical stats from Google Analytics to Plausible.

## Privacy-first web analytics

We're a privacy-first web analytics service and we minimize any data collection in general. We don't use cookies, browser cache nor local storage to identify visitors. We don’t generate any persistent identifiers and there's no cross-site nor cross-device tracking with Plausible.

Our priority has always been to never collect nor store any personal data in the first place, so these types of rulings affect us less than Google Analytics and other services that are part of surveillance capitalism. Still, since [the EU-US Privacy Shield was invalidated](https://noyb.eu/en/project/eu-us-transfers), we started putting more resources into using EU owned and operated service providers.

We've always stored all the site data we collect in the EU. In the past, we used DigitalOcean for the servers and Netlify for the CDN and DDoS protection. Despite us hosting the data in the EU, these were both US-owned operators. We've since changed to exclusively use servers and cloud infrastructure owned and operated by European providers instead.

## Powered by European-owned cloud infrastructure

In 2021, we moved to Hetzner, so all of the data we collect is hosted in Germany on a German-owned server. In early 2022, we made the switch to Bunny (a Slovenian-owned provider) for the global CDN, DNS and DDoS protection:

* All of the data that Plausible tracks and collects is kept fully secured, encrypted and hosted on renewable energy powered server in Falkenstein, Germany. Hetzner, a European company, owns the server. This ensures that all of the website data is being covered by the European Union's strict laws on data privacy. Your website data never leaves the EU.
* For the CDN and DNS, we use Bunny, another European-owned provider from Slovenia. Using a global CDN means having a fast loading script no matter where your visitors are based. We're proud to have [one of the most lightweight JavaScript snippets](https://plausible.io/lightweight-web-analytics) in the analytics industry. Our script will not add any bloat to your website or cause any performance issues.

You don't have to worry about EU-US data transfer regulations when using Plausible. Your website and visitor data is exclusively processed with servers and cloud infrastructure owned and operated by European companies.

As always with Plausible, we're transparent and open source. Don't like the European Union and the European-owned cloud providers we use for our infrastructure? You can [self-host our analytics](https://plausible.io/self-hosted-web-analytics) with any cloud provider and in any country you wish. Even in the USA.

You can read more about what makes Plausible a [privacy-first web analytics tool](https://plausible.io/privacy-focused-web-analytics) and a more technical overview in [our data policy](https://plausible.io/data-policy).

## We choose the subscription business model rather than surveillance capitalism

Plausible Analytics is [not free unlike Google Analytics](https://plausible.io/paid-analytics-vs-free-ga). Plausible is not collecting and analyzing vast amounts of personal information from web users and using these behavioral insights to sell advertisements. With Plausible, you 100% own and control all of your website data. This data is not being shared with or sold to any third parties.

We choose the subscription business model rather than the business model of surveillance capitalism. To keep the project development going, stay in business, continue putting effort into building a better product and cover our costs, we need to charge a fee.

Feel free to explore Plausible using our trial. We have [a free 30-day trial](https://plausible.io/register) with no credit card required. It should give you enough time to test the features you're interested in. This will give you a better idea of how it all works and whether Plausible is the right solution for your needs.

We don't do [any paid ads, retargeting and other privacy-intrusive marketing](https://plausible.io/blog/best-marketing-practices). We rely on people like you who enjoy what we do to help us spread the word and de-Google more sites. Thank you for being so supportive!

From 🇪🇺 with ❤️

[Your Plausible team](https://plausible.io/about)
