# Fulfilment Workbench

I built a Next.js demo to make it clear what can happen next on a device order. A queue shows the orders at each stage. The selected order shows the units on hand, the reservations and the stock still available.

## From request to activation

```mermaid
flowchart LR
  Q[Queued] --> R[Reserve stock]
  R --> H[Dispatch or collect]
  H --> A[Activate device]
  A --> C[Complete]
  A -->|Timeout| T[Retry activation]
  T --> C
  R -->|Cancel before handoff| S[Release reservation]
```

The shortage example asks for eight sensors when only five are available. The reservation is rejected and the stock stays unchanged. A successful reservation lowers available stock. Dispatch or collection removes the reserved units from stock. Cancellation before handoff releases them.

Handoff and activation are separate. The first activation attempt in the demo times out. The retry adds a confirmation to the order’s activity history, so the operator can see both outcomes.

## What the demo covers

Orders, items and operational events are invented. The state lives in a single browser tab. A shared inventory service would need to enforce the same rules in a transaction and retain an audit record on the server.
