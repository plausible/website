---
layout: article
title: "Plausible security and compliance documentation"
description: "DPA, data policy, security overview, EU hosting, subprocessors, SSO and uptime. Everything a procurement or legal team needs to evaluate Plausible as a vendor."
permalink: /compliance
cta_headline: "Ready? Your legal team will approve"
---

Plausible is typically straightforward to approve in vendor reviews. Not because of optimized paperwork, but because the product does not collect personal data, does not use cookies and does not send visitor data outside the EU. A simpler product means a simpler review. Organizations like Hugging Face, Harvard and the UK, Scottish and Welsh governments have completed this review and run Plausible at scale.

For purchasing steps, payment-recipient details and supplier documentation, see [Purchasing and vendor information](https://plausible.io/procurement).

## Why Plausible is low-risk to approve

Plausible does not collect personal data or track individual users. This puts it in a different category from most analytics tools in a vendor risk assessment.

Specifically:

- No personal data is collected. IP addresses are only used to generate a daily rotating visitor hash and are never stored. No device fingerprints or persistent identifiers of any kind.
- No cookies are set. Nothing to consent to, no cookie banner required on your site.
- All visitor data is processed and stored in the EU on servers owned by European companies, and never leaves the EU.
- No data is shared with or sold to third parties.
- A DPA is in place automatically for all customers. You do not need to request one.

An independent review by a data protection lawyer confirms Plausible requires no cookie consent. Visitor data is pseudonymized on arrival and fully anonymized within 24 hours, so it can be processed on the basis of legitimate interest. [Read the full legal assessment](https://plausible.io/blog/legal-assessment-gdpr-eprivacy).

{% include cta-box.html
  headline="Evaluate Plausible while the review runs. 30-day free trial, no credit card required"
  link="/register"
  link_text="Start free trial"
  secondary_link="/plausible.io"
  secondary_text="View live demo"
%}

## Legal documents

- **[Data Processing Agreement (DPA)](https://plausible.io/dpa)**: covers GDPR obligations, processor responsibilities, data location, breach notification (48-hour obligation), audit rights and subprocessor controls. Applies to all customers automatically.
- **[Privacy policy](https://plausible.io/privacy)**: how Plausible handles data related to account holders.
- **[Terms of service](https://plausible.io/terms)**: the contract governing use of Plausible.
- **[Imprint](https://plausible.io/imprint)**: legal entity details, company registration and registered address.

## Data handling

- **[Data policy](https://plausible.io/data-policy)**: what Plausible collects from your website visitors, how it is stored, and the technical method used to count unique visitors without cookies or personal data.
- **[Subprocessors](https://plausible.io/privacy#subprocessors)**: the third-party services Plausible uses to operate and what data each handles.

## Security

- **[Security overview](https://plausible.io/security)**: technical and organizational security measures including infrastructure, access controls, encryption, backups, monitoring and software update practices.
- **[Vulnerability disclosure program](https://plausible.io/vulnerability-disclosure-program)**: how to report security vulnerabilities and how they are handled.
- **[Open source code](https://github.com/plausible/analytics/)**: Plausible's source code is publicly available for independent audit.

## Infrastructure and availability

- **[EU hosting](https://plausible.io/eu-hosted-web-analytics)**: which infrastructure providers are used, where data is stored and what this means for GDPR compliance.
- **[Status and uptime](https://status.plausible.io)**: current and historical uptime for all Plausible services.

## Enterprise access controls and data portability

Available on Enterprise plans:

- **[Single Sign-On (SSO)](https://plausible.io/docs/sso)**: SAML 2.0 support for Google Workspace, Okta and Microsoft Entra ID.
- **[Scheduled raw event data exports](https://plausible.io/docs/raw-data-export)**: export raw event data to your own data warehouse for deeper analysis or internal compliance requirements.

## Security questionnaires

The documents above answer most questions in standard vendor security reviews.

We don't hold SOC 2 or ISO 27001 certification yet. Our SOC 2 Type II audit is in progress. Until then, our completed CAIQ Lite, the Cloud Security Alliance's standard security questionnaire, covers our security practices in one place.

Our DPA is part of our terms and applies automatically, so no signature is needed. If your organization still requires a signed copy, or needs our CAIQ Lite security questionnaire or VPAT 2.5 Accessibility Conformance Report, email us at [hello@plausible.io](mailto:hello@plausible.io) and we'll send them over.

If anything is not covered, [contact us](https://plausible.io/contact) with your specific questions and we'll be happy to help.
