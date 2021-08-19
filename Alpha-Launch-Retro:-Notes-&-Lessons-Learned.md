From Launch Retrospective on Aug 16, 2021

> Table of Contents
>
> - [Taking Ownership of the Product](#taking-ownership-of-the-product)
> - [Thinking Differently about Accessibility](#thinking-differently-about-accessibility)
> - [Path to Open Source](#path-to-open-source)
> - [Excessive Environment, Not Security](#excessive-environment--not-security)
> - [What Testing Should Look Like](#what-testing-should-look-like)

## Taking Ownership of the Product

Development of the Data Patterns Library is led by members of the Client Data and Personalization (CDP) / Data team at the Digital Experience and Client Data (DECD) – Service Canada's digital channel. The Data team often gets associated with our colossal main project – the Service Analytics Evidence Base (SAEB), which aims to gather analytics from across our services to make improvements to policies, services, and users' experiences – but that's not all we do. 

The Data Patterns Library for instance is a part of SAEB, but also its own distinct product. We attribute its individual success as a product to a few things:

1. **It has a catchy name.** - This made the product quickly recognizable and helped it stand out from its parent project.
2. **We have a strong vision statement** - Having a clear idea of our ideal future and who it should benefit kept us all focused on the goal to deliver and begin testing the Alpha Prototype. 
    > Reusable design patterns and components that give people more power over their data and help teams build more trustworthy digital services.
3. **We have freedom (mostly) to choose our tools and way of working.** - Being empowered to make decisions for ourselves about our tech stack and how we want to organize ourselves helped us do our best in a short period of time.

## Thinking Differently about Accessibility

Every public-facing site we publish has to be complaint with Web Content Accessibility Guidelines (WCAG) Level AA by law. There's no getting around that, and for good reason! We want our services to serve everyone. As a fixed, legal requirement, we and other teams often look at doing an accessibility audit as a gate - something we have to get through in order to release a service. 

Our experiences going though the accessibility audit changed our perspective. The audit wasn't just about completing a compliance checklist, a bot can do that. The auditors took time to thoroughly navigate the site and assess it for things computers won't be able to find. Doing that took time, quite a bit of it - the turn around time on the audit was almost 3 weeks! 

This made us think, about the (many) problems with treating accessibility as a compliance checklist or a gate instead of an ongoing practice, maintenance, or duty of care. If we reduce accessibility to a gate, we not only create organizational bottlenecks or contribute to technical debt but fail to do our very best serve the diverse needs of our users.

For example, if we take the time to regularly check in with accessibility audits – whether it's every other month or every 25 pull requests – we can ensure we're nimble, can stay on top of any issues that might come up, and are keeping up with emerging research or new standards on accessibility. Instead of just complying, we demonstrate our commitment to accessibility all along the way and might not need to include audits as a release gate. This could reduce the risk of failing to meet launch deadlines but also increase the quality and innate accessibility of our services by allowing more time to identify and address issues when they arise.

## Path to Open Source

One of our goals for the Alpha launch was to be fully open-source from day one. After researching different licenses and their requirements we decided to go with the combination of:

* Crown Copyright (current, standard practice for anything government-related)
* Open Government Licence - Canada (to cover our content)
* MIT Licence (to cover our code)

Getting approval to go open-source, however, flung us down some surprising rabbit-holes! 
While Treasury Board Secretariat policies support an open by default approach, there are still many formal and informal barriers to working and releasing in the open within government. Right now, there is a lot of conflicting guidance on the steps to make a product open-source at ESDC and experiences of how to actually make it happen. 

TBS policies and papers state that each ministry or department should have their own Open-Source Software framework.
ESDC has an OSS Management Framework, but it ironically isn't very open - it's available on our intranet and many of the links/flows are broken. Within the OSS Management Framework there are approval processes for contributing to existing or external OSS and processes for applying OSS licenses to software developed with ESDC. 

The latter process includes opening a National Service Desk Ticket (couldn't find how to request this service), filling out an MOU (had to dig up separately on Sharepoint), and securing approvals from an intellectual property authority as well as the relevant Director General. These are among other optional steps such as getting Legal review.

Simultaneously, teams have developed their own practices in response to the friction-full user experience and lack of clarity around who is responsible for each step within these Frameworks. As a result, the form and process the OSS Framework suggested completing was entirely different from ones which other teams suggested when asked.

In the end, we followed the lead of other DECD and ESDC Developer Experience projects and requested approval only from our Director General given the low-risk nature of our prototype. They agreed and we published our licenses in time for launch!

## Excessive Environment, Not Security

Leading up the the public release, with less than a week to go, we were told IT Security would not approve the platform we chose to host the site on; not because it was unsecure, but because ESDC doesn't own it. There are a few reasons behind this that are not clear on the surface, but they also are not part of the learnings we want to capture here. We were ultimately left to make a choice, either push back and have IT Security properly assess an appropriate hosting platform for the solution (which would likely take months), or change to a hosting platform that was on a pre-approved list. Now that wouldn't be all that bad if changing a pre-approve hosting platform actually made the site and our network more secure, but it did the opposite by creating more decencies and increasing the security risk profile.

If you look at the Data Patterns repository, you may notice, all we built was a static html site, where the only user interaction points are clicking links. So the risk profile of this site is very low, not to mention it's a prototype. We intended on using GitHub Pages as our hosting platform, which means if the hosting platform is compromised, it wouldn't be ESDC that is compromised, it's GitHub and Microsoft that get compromised. So using this platform, shouldn't increase our risk.

Instead the pre-approved platform we chose to go with (**so we could release on time**) meant containerizing our static site with docker, pushing the image to Azure Container Registry on ESDCs cloud tenant. Which then uses Helm to orchestrate a Kubernetes cluster that hosts and manages the docker image. We also then had to use TeamCity to manage the deployments into the ESDC cloud tenant. _**All for a static html site!**_

So this not only opened doors into that network, but now there are many additional components to secure that we are responsible for. That also, if compromised, could compromise ESDC and other applications. _Of course we did our due diligence to ensure this wouldn't happen, but it has added extra unnecessary risk._

We also need to clearly make note of the fact that IT Security didn't not run any security tests against this site or environment. And by all accounts no assessment, perceived or actual, was done. We meet a checklist, so it was signed off on. This means if we want to ensure we are releasing secure sites and applications, we need to do our own security assessment for risk, and test appropriately for the level of risk.

## What Testing Should Look Like

_Coming soon_
