| Date |
| --- |
| Aug 16, 2021 |

# Alpha Launch Retro, Notes & Lessons Learned

> Table of Contents
>
> - [Taking Ownership of the Product](#taking-ownership-of-the-product)
> - [Looking at Accessibility Differently](#looking-at-accessibility-differently)
> - [Path to Open Source](#path-to-open-source)
> - [Excessive Environment, Not Security](#excessive-environment--not-security)
> - [What Testing Should Look Like](#what-testing-should-look-like)

## Taking Ownership of the Product

In Client Data & Personalization we have made a bit of a name for ourselves, but it's not always the name we want. We often get associated to our colossal project title, Service Analytics Evidenced Based, but that's not all we are. Data Patterns is a part of it, but it is it's own district part. From all appearances, it seems data patterns stood out from it's parent project title. We are attributing that success to two things:

1. **It has a catchy name.** - Simply put, it made it stand out and recognizable.
2. **We had a strong vision statement** - We can honestly attest to this helping keep us all focused on the goal to deliver the Alpha MVP. 
    > Reusable design patterns and components that give people more power over their data and help teams build more trustworthy digital services.

## Looking at Accessibility Differently

So every site we publish that is public facing has to be complaint with Web Content Accessibility Guidelines (WCAG) Level AA by law. There's no getting around that. So we often look at doing an accessibility audit as part of our release gate. Our experiences going though the accessibility audit changed our perspective. The audit wasn't just completing a compliance checklist, a bot can do that. The auditors actually took time to click on the site and assess it; for things computers won't be able to find. Doing that took time, quite a bit actually. The turn around time on the audit was almost 3 weeks!

BUT! If we take the time to regularly check in with accessibility audits, whether it's every other month or every 25 pull requests; we can ensure we stay on top of any issues that might come up and even new standards on accessibility. And if we are doing that, showing and ensuring we are committed to improving the accessibility, having an audit, shouldn't need to be part of our release gate.

## Path to Open Source

## Excessive Environment, Not Security

## What Testing Should Look Like
