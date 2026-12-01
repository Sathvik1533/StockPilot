# 3D Warehouse Specification

**Status:** Concept specification; requires real warehouse data model validation.

## Purpose

Show where inventory is stored and whether proposed incoming stock can fit. The scene is an operational visualization, not a source of truth; database records remain canonical.

## Stack

Three.js + React Three Fiber + Drei. Use a simplified 3D scene with selectable zones/racks/bins and overlays. Avoid CAD-level detail in MVP.

## Interactions

- Select warehouse, zone, rack or location.
- Show capacity, occupied and available amounts with unit and data freshness.
- Select product to highlight locations.
- Simulate incoming quantity and show fit/overflow.
- Display warnings where dimensions or capacity data are missing.
- Offer a 2D list/table fallback.

## Data contract

Each visualized location references a canonical `StorageLocation` ID. Store dimensions, capacity type/unit, occupancy calculation timestamp and source. Never infer physical fit from volume alone if stacking, shape, segregation or handling rules are relevant.

## Performance and accessibility

- Lazy load scene.
- Limit geometry and texture size.
- Use instancing for repeated rack elements.
- Provide keyboard-accessible controls and text alternative.
- Respect reduced motion.
- Detect WebGL failure and fall back to 2D.
- Test low-powered mobile devices.

## MVP boundary

Begin with a simplified interactive visualization of zones/racks and capacity status. Advanced simulation, photorealistic assets and mascot are later polish, not blockers for inventory value.
