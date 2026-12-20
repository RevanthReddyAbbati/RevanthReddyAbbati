[![Revanth Reddy Abbati — Customer Success Engineer in Hyderabad, India. A metro passes Charminar at sunset.](./assets/skyline.svg)](https://revanthreddyabbati.web.app/)

<p align="center">
  <a href="https://revanthreddyabbati.web.app/"><img src="./assets/portfolio.svg" width="32%" alt="Portfolio"></a>
  <a href="https://revanthreddyabbati.web.app/resume.pdf"><img src="./assets/resume.svg" width="32%" alt="Résumé"></a>
  <a href="https://www.linkedin.com/in/revanth-reddy-abbati/"><img src="./assets/social.svg" width="32%" alt="LinkedIn"></a>
</p>

**I debug delivery problems and build tools for the people who solve them.**

At **DispatchTrack**, I support **200+ customers**. I earned a promotion from Technical Support Analyst to Customer Success Engineer within eight months and onboarded **14 customers** in my first five months in the role.

“Who gets the next ticket?” That question led me to build the [Support Ops Suite](https://revanthreddyabbati.web.app/#work), four tools for ticket assignment, case reviews, calls and onboarding.

## Try something I built

<p align="center">
  <a href="https://revanthabbati.github.io/PayloadGenerator/"><img src="./assets/payload.svg" width="49%" alt="Payload Studio — Generate sample orders for API testing"></a>
  <a href="https://play.google.com/store/apps/details?id=com.vytara.app"><img src="./assets/training.svg" width="49%" alt="Vytara — Get my fitness tracker on Google Play"></a>
  <br>
  <a href="https://revanthreddyabbati.github.io/TripPlanner/"><img src="./assets/travel.svg" width="49%" alt="Itinera — Plan a group trip"></a>
  <a href="https://revanthreddyabbati.github.io/PdfEditor/"><img src="./assets/document.svg" width="49%" alt="Folio PDF — Edit a PDF in your browser"></a>
</p>

<details>
<summary><strong>Explore the code behind the apps</strong></summary>

- **[Itinera](https://github.com/RevanthReddyAbbati/TripPlanner)** · See how the [TypeScript scheduler](https://github.com/RevanthReddyAbbati/TripPlanner/blob/main/src/engine/aiEdits.ts) handles AI suggestions without moving fixed stops.
- **[Folio PDF](https://github.com/RevanthReddyAbbati/PdfEditor)** · The [PDF export logic](https://github.com/RevanthReddyAbbati/PdfEditor/blob/main/assets/js/export.js) keeps signatures aligned when a page rotates.
- **[Vytara](https://github.com/RevanthReddyAbbati/vytara)** · Explore the [web app](https://vytara.web.app/) to log workouts and see which muscles each exercise targets.

</details>

## Can you spot the bug?

A sample delivery in Hyderabad is booked for **9:00 AM IST**. The driver’s app shows **2:30 PM IST**. Here’s the request the app received.

```json
{ "deliver_at": "2030-01-15T09:00:00Z" }
```

<details>
<summary><strong>Reveal the fix</strong></summary>

The final `Z` means UTC. The app added 5 hours and 30 minutes to display the time in India.

For 9 AM in Hyderabad, send `2030-01-15T09:00:00+05:30` or the equivalent `2030-01-15T03:30:00Z`. I’d replay both in Postman, compare the timestamps in Elasticsearch and check the driver’s screen.

</details>

<details>
<summary><strong>My technical toolkit</strong></summary>

- **Integrations** · REST APIs, Postman, JSON, XML, NetSuite, Twilio, Plivo
- **Diagnostics** · SQL, Elasticsearch, AWS S3, application logs
- **Product development** · JavaScript, TypeScript, React, Firebase, HTML, CSS, Git
- **Support and QA** · Zendesk, Jira, Confluence, regression testing, mobile release validation

</details>
