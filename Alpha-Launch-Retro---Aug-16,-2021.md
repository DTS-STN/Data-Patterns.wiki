# Data Patterns Alpha Launch Retro, Notes & Lessons Learned - Aug 16, 2021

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
2. **We had a strong vision statement** - We can honestly attest to this helping keep us all focused on the goal to deliver the Alpha Prototype. 
    > Reusable design patterns and components that give people more power over their data and help teams build more trustworthy digital services.

## Looking at Accessibility Differently

So every site we publish that is public facing has to be complaint with Web Content Accessibility Guidelines (WCAG) Level AA by law. There's no getting around that. So we often look at doing an accessibility audit as part of our release gate. Our experiences going though the accessibility audit changed our perspective. The audit wasn't just completing a compliance checklist, a bot can do that. The auditors actually took time to click on the site and assess it; for things computers won't be able to find. Doing that took time, quite a bit actually. The turn around time on the audit was almost 3 weeks!

BUT! If we take the time to regularly check in with accessibility audits, whether it's every other month or every 25 pull requests; we can ensure we stay on top of any issues that might come up and even new standards on accessibility. And if we are doing that, showing and ensuring we are committed to improving the accessibility, having an audit, shouldn't need to be part of our release gate.

## Path to Open Source

## Excessive Environment, Not Security

Leading up the the public release, with less than a week to go, we were told IT Security would not approve the platform we chose to host the site on; not because it was unsecure, but because ESDC doesn't own it. There are a few reasons behind this that are not clear on the surface, but they also are not part of the learnings we want to capture here. We were ultimately left to make a choice, either push back and have IT Security properly assess an appropriate hosting platform for the solution (which would likely take months), or change to a hosting platform that was on a pre-approved list. Now that wouldn't be all that bad if changing a pre-approve hosting platform actually made the site and our network more secure, but it did the opposite by creating more decencies and increasing the security risk profile.

If you look at the Data Patterns repository, you may notice, all we built was a static html site, where the only user interaction points are clicking links. So the risk profile of this site is very low, not to mention it's a prototype. We intended on using GitHub Pages as our hosting platform, which means if the hosting platform is compromised, it wouldn't be ESDC that is compromised, it's GitHub and Microsoft that get compromised. So using this platform, shouldn't increase our risk.

Instead the pre-approved platform we chose to go with (**so we could release on time**) meant containerizing our static site with docker, pushing the image to Azure Container Registry on ESDCs cloud tenant. Which then uses Helm to orchestrate a Kubernetes cluster that hosts and manages the docker image. We also then had to use TeamCity to manage the deployments into the ESDC cloud tenant. _**All for a static html site!**_

So this not only opened doors into that network, but now there are many additional components to secure that we are responsible for. That also, if compromised, could compromise ESDC and other applications. _Of course we did our due diligence to ensure this wouldn't happen, but it has added extra unnecessary risk._

We also need to clearly make note of the fact that IT Security didn't not run any security tests against this site or environment. They only assessed the perceived risk and did not identify actual vulnerabilities or the "real risk" of releasing the site. We meet their checkbox, so they signed off on it. This means if we want to ensure we are releasing secure sites and applications, we need to do our own security testing.

## What Testing Should Look Like
