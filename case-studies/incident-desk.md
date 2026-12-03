# Incident Desk

**My role:** I designed and built this Next.js prototype, including the replay endpoint, alert queue, evidence view, and handoff drafts.

I built the desk around three questions an on-call reviewer needs to answer: which service is affected, what did the source report, and who should take the next action? The replay uses fixtures based on Google Cloud Monitoring, Security Command Center, Alertmanager, Grafana, and MQTT event formats.

![Incident Desk queue with filters, replay clock, source counts and a selected alert](images/incident-queue.webp)

## Demo walkthrough

1. Open a signal from the queue. The detail pane keeps its source ID, provider state, timestamps, and evidence together.
2. Enter an owner and a decision under **Human triage**, then select **Save review**. Saving changes the review and keeps the provider state visible.
3. Choose **Jira** under **Action draft**. The resulting text carries the source ID, owner, and decision. The reviewer can also choose Teams or Confluence and copy the draft for manual handoff.

![Jira action draft with a simulated source record, demo assignee and review decision](images/incident-handoff.webp)

## Earthquakes near infrastructure

The map uses sample earthquakes around a fictional CDN site. The 3D columns encode magnitude. The distance list and simulated uptime metrics sit beside the map so an operator can identify which site's telemetry to check. A flat view exposes the same events.

![Incident Desk earthquake overlay with magnitude columns and a distance-sorted event list](images/incident-earthquake-3d.webp)

## How the replay works

```mermaid
flowchart LR
  A[Synthetic provider events] --> B[Validate and normalize]
  B --> C[Select replay tick]
  C --> D[Next.js read-only route handler]
  D --> E[Filter queue and inspect source evidence]
  E --> F[Record review in browser tab]
  F --> G[Prepare a draft for manual handoff]
```

I kept source state separate from review state so an acknowledgement cannot read like “the service recovered.” The replay keeps later events out of earlier snapshots. The route validates the tick, disables caching, and applies a process-local request budget. That keeps the prototype small. Multiple server instances would need a shared quota, and a production workflow would need authenticated ingestion and durable review history.

The desk also has an earthquake view using public USGS observations and fictional site locations, plus browser-side summaries for selected npm audit and Trivy reports. These inputs help a reviewer decide what to inspect next.

## What I verified

- Ran the Next.js build locally and followed the review flow in Chromium. Saving a review left the source facts intact, and the generated Jira draft included the entered owner and decision.
- Eighteen repository tests cover replay ordering, provider state mapping, duplicate alerts, request bounds and rate-limit responses, and geospatial and audit-input handling.
- The screens show a synthetic replay. They provide no evidence of a production incident, an external handoff, or an operational outcome.
