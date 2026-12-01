# Frontend Page Specification

**Status:** Draft; exact navigation validated during UX discovery.

## Public pages
- `/` landing page: product proposition, workflows, feature proof, CTA, privacy/trust.
- `/product` product overview.
- `/how-it-works` end-to-end workflow.
- `/security` security and data handling, only claims that are implemented.
- `/contact` contact/demo request.
- `/privacy`, `/terms`.
- Custom not-found and error pages.

## Authenticated pages
- `/app` or `/dashboard`: priority actions, inventory health, data freshness.
- `/inventory`: searchable stock table, filters, exceptions.
- `/inventory/[id]`: movement history, supplier links, forecast context.
- `/procurement`: requisitions, recommendations and purchase orders.
- `/procurement/[id]`: approval, supplier response, partial receipt timeline.
- `/suppliers`: supplier list and performance.
- `/suppliers/[id]`: product relationships, lead-time evidence and history.
- `/warehouses`: locations and utilization.
- `/warehouses/[id]/map`: 2D/3D warehouse view.
- `/intelligence`: forecast runs, recommendations and explanations.
- `/simulator`: what-if scenarios.
- `/imports`: upload, mapping, preview, validation and batch history.
- `/documents`: uploaded documents and extraction review.
- `/analytics`: inventory and procurement metrics.
- `/integrations`: provider connection and status.
- `/team`, `/audit`, `/settings`.

## Shared states

Every data-driven page defines loading/skeleton, empty, error, permission-denied, stale-data, success and disabled states. Destructive actions require confirmation. Tables support mobile alternatives such as cards or responsive detail views; do not simply shrink a desktop table.

## Navigation principles

Prioritize tasks by user role. Avoid exposing every module to every user. Mobile navigation should support the most frequent operational tasks without hiding critical status.
