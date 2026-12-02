# Fulfilment Workbench

**My role:** I designed the order state model and built the Next.js queue, inventory view, exception states, and activity history.

I wanted someone working an order to see which action is available and what it will do to stock. The demo shows units on hand, reserved, and available beside the order.

![Fulfilment Workbench showing a failed reservation for eight sensors when only five are available](images/fulfilment-shortage.webp)

## Demo walkthrough

1. Open **Review order** from the stock-shortage notice. Order FW-1041 asks for eight sensors and has five available. **Reserve stock** reports the shortage and leaves inventory unchanged.
2. On FW-1042, reserving three gateways reduces available stock from nine to six. Dispatch leaves six on hand, zero reserved, and six available.
3. Open handed-over order FW-1037 and select **Activate device**. After the simulated timeout, use **Retry activation**. The activity list preserves the timeout and shows the confirmation below it.

![Order activity shows an activation timeout followed by a confirmed retry](images/fulfilment-activation.webp)

## Order and inventory rules

```mermaid
flowchart LR
  Q[Queued] -->|Enough stock| R[Reserved]
  Q -->|Shortage: stock unchanged| Q
  R -->|Dispatch or collect| H[Handed over]
  R -->|Cancel and release stock| X[Cancelled]
  H -->|Timeout: retry available| H
  H -->|Activation confirmed| C[Complete]
```

I put the transition rules in a TypeScript function shared by the controls and the tests. The function can reject a repeated handoff before it moves stock again. Keeping inventory in the browser makes the flow easy to reproduce with a reset. A shared inventory service would need atomic reservations and a durable server-side audit record.

## What I verified

- In Chromium, the shortage left stock unchanged. Retrying activation preserved both activity entries in order.
- Five repository tests cover reservation and one-time handoff, an unchanged shortage, inventory history, cancellation, and retry.
- Orders, items, and operational events are synthetic. The screenshots document the demo’s behavior.
