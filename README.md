<p align="center">
  <picture><source media="(prefers-color-scheme: dark)" srcset="./assets/identity-dark.svg"><img src="./assets/identity-light.svg" alt="Revanth Reddy Abbati, Customer Success Engineer at DispatchTrack, Hyderabad, India" width="60%"></picture><img src="https://revanthreddyabbati.web.app/images/studio.webp" width="39%" alt="Revanth Reddy Abbati">
</p>

<p align="center">
  <a href="https://revanthreddyabbati.web.app/"><strong>Portfolio</strong></a> &nbsp; · &nbsp; <a href="https://revanthreddyabbati.web.app/resume.pdf"><strong>Résumé</strong></a> &nbsp; · &nbsp; <a href="https://www.linkedin.com/in/revanth-reddy-abbati/"><strong>LinkedIn</strong></a> &nbsp; · &nbsp; <a href="mailto:revanthreddy.abbati@gmail.com"><strong>Email</strong></a>
</p>

I help logistics teams get their first delivery live, troubleshoot the integrations behind each order and build software for my support team.

![200+ active customer accounts, 14 clients onboarded and 4 support tools built](./assets/impact.svg)

I joined **DispatchTrack** as a Technical Support Analyst and earned a promotion to **Customer Success Engineer** within eight months. In my first five months in the new role, I guided 14 customers through setup, integration testing, training and launch.

## How I investigate a missing order

*“The order is in NetSuite. Why can’t our driver see it?”* Here’s how I’d trace a sample order across systems.

![Example order flow from NetSuite through a REST API to DispatchTrack and the driver's app](./assets/integration.svg)

1. **Reproduce the issue.** I compare the order ID and delivery date in NetSuite with the JSON or XML request in Postman.
2. **Find the last successful step.** I trace the ID in Elasticsearch and check the saved record with SQL. Did the request fail, or did the order arrive without a driver assignment?
3. **Verify the fix with the customer.** I check the dispatch view and the driver’s app, then explain what changed. If it’s a product defect, I give engineering the steps to reproduce it and retest with QA.

## Software I built for support teams

**[Payload Studio ↗](https://revanthabbati.github.io/PayloadGenerator/)**  
To test an integration without reusing customer data, start with a random sample order. Change its status or ID format and export a batch as JSON, XML or CSV.

**[Support Ops Suite ↗](https://revanthreddyabbati.web.app/#work)**  
My team needed a fair way to assign Zendesk tickets and a consistent way to review them. I built two tools for that work, then added a call tracker and a shared checklist for customer kickoffs.

## Selected engineering work

- **[Itinera](https://github.com/RevanthReddyAbbati/TripPlanner)** · The [TypeScript scheduling logic](https://github.com/RevanthReddyAbbati/TripPlanner/blob/main/src/engine/aiEdits.ts) keeps fixed stops in place when an AI assistant suggests itinerary changes. [Try the planner](https://revanthreddyabbati.github.io/TripPlanner/)
- **[Folio PDF](https://github.com/RevanthReddyAbbati/PdfEditor)** · I wrote a [coordinate mapper](https://github.com/RevanthReddyAbbati/PdfEditor/blob/main/assets/js/export.js) to keep annotations aligned on rotated pages during export. [Open the editor](https://revanthreddyabbati.github.io/PdfEditor/)
- **[Vytara](https://github.com/RevanthReddyAbbati/vytara)** · I shipped a fitness tracker for workout logging, nutrition and body measurements on the [web](https://vytara.web.app/) and [Google Play](https://play.google.com/store/apps/details?id=com.vytara.app).

<details>
<summary><strong>Technical skills and tools</strong></summary>

- **Integrations** · REST APIs, JSON, XML, Postman, NetSuite, Twilio, Plivo
- **Diagnostics** · SQL, Elasticsearch, AWS S3, log analysis
- **Customer success** · Onboarding, training, technical escalations, Zendesk, Jira, Confluence
- **Development and QA** · JavaScript, TypeScript, React, Firebase, Git, regression testing, mobile release validation

</details>
