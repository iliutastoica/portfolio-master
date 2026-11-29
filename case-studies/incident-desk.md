# Incident Desk

## What I built

I wanted a reviewer to answer three questions quickly. Which service is affected? What does the source actually say? Who should take the next action?

I built a Next.js desk with a searchable alert queue, a replay clock, and a detail pane for source evidence and human triage. The queue uses synthetic records shaped like Google Cloud Monitoring incidents, Security Command Center findings, Alertmanager and Grafana alerts, and MQTT service health events.

## From signal to handoff

A reviewer can narrow the queue by severity or source and use the trend chart to see how the replay develops. A synthetic traffic surge is shown as a suspected DDoS signal. The reviewer still has to establish the impact and decide whether it is an incident.

The provider’s status remains visible when a reviewer assigns an owner or records a decision. From that review, the desk prepares drafts for Teams, Jira or Confluence. A person checks the draft and sends it through the destination system.

## Boundaries and tradeoffs

The app serves a bounded replay API and applies a request limit. Replay providers use fixtures and review notes stay in the browser session. A production setup would need authenticated provider ingestion, shared rate limits, and a durable audit trail.

Outside the replay, reviewers can load public USGS observations and plot their distance from fictional sites. They can also open an npm audit or Trivy report in the browser to see findings by severity. A nearby earthquake gives a reason to check telemetry. The site names and readings are invented.

I use a chart to make the trend visible and keep readable counts and statuses beside it. The reporting design notes treat awareness and classification as separate timestamps so a reviewer can assess the relevant rule. The prototype leaves that assessment and any submission to the reviewer.
