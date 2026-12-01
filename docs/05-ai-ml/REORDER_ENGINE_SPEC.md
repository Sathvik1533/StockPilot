# Dynamic Reorder Engine Specification

**Status:** Draft; numeric policies require business validation.

## Concepts

- `on_hand`: physically recorded quantity.
- `reserved`: quantity committed to existing demand.
- `confirmed_incoming`: quantity on approved/confirmed open purchase orders, excluding already received quantities.
- `inventory_position`: on_hand + confirmed_incoming - reserved (plus/minus any explicitly defined backorder policy).
- `lead_time`: elapsed time between defined supplier order and receipt milestones.
- `demand_during_lead_time`: expected demand over the replenishment lead-time horizon.
- `safety_stock`: buffer based on service policy and demand/lead-time variability.
- `reorder_point`: demand during lead time + safety stock.
- `suggested_order_qty`: quantity needed to restore target position, rounded to MOQ/pack constraints and adjusted for capacity.

## Baseline formulation

`ROP = expected_demand_during_lead_time + safety_stock`

`raw_order_qty = max(0, target_stock_position - inventory_position)`

Then apply:
- MOQ;
- supplier pack size / order multiple;
- purchase budget if configured;
- storage capacity;
- shelf-life/expiry policy if applicable in a future vertical;
- supplier availability and order calendar if known.

A simple baseline target may be `ROP + demand over review period`; exact policy must be selected with pilot businesses. Do not assume one universal formula fits all.

## Lead-time uncertainty

Use observed order-to-receipt durations with outlier/data-quality review. Prefer robust quantiles/empirical distributions when sample size allows. If there are too few observations, use supplier-provided estimate or business-configured fallback and clearly label it.

## Capacity constraints

Capacity feasibility is only as accurate as dimensions, units, location rules, stackability and existing occupancy. If required data is missing, return `capacity_status=unknown` and require review; do not assert fit.

## Output contract

Recommendation includes inventory position components, demand estimate, lead-time estimate and sample count, safety-stock policy, reorder point, raw and rounded quantity, capacity result, constraint adjustments, data warnings, algorithm version and reproducible input snapshot reference.

## Safety rules

- No recommendation directly changes inventory.
- No recommendation automatically approves or sends a PO in MVP.
- If data is insufficient, return no numeric recommendation or a clearly labelled conservative fallback.
- Preserve user edits and reason for override.
