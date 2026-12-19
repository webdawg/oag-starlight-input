# OAG Starlight Input Specification

## Purpose

`oag-starlight-input` defines the observation and spatial-indexing layer for a machine that begins at a single point of origin and progressively constructs a snapshot of remotely observed space as its observation radius expands outward, potentially across light-years.

The system models an expanding observational volume. It does not imply instantaneous access to the present state of distant objects.

## Physical and temporal model

Every observation preserves:

- origin position;
- coordinate system and reference frame;
- observation/receipt time;
- estimated source or emission time when available;
- distance and direction from the origin;
- estimated signal travel time;
- uncertainty, confidence, and provenance.

Distant observations lie on the machine's past light cone. The implementation must distinguish observation time, estimated source time, and software model time.

## Expanding shells

The observation volume is partitioned into immutable, addressable shells:

```text
R0 -> R1 -> R2 -> R3 -> ... -> light-years
```

A shell records the observations available for a radius interval and snapshot generation. Shell boundaries, units, coordinate conventions, and time semantics must be explicit.

## Observation schema

```json
{
  "observation_id": "uuid",
  "origin": {
    "position": [0.0, 0.0, 0.0],
    "coordinate_system": "ICRS",
    "reference_frame": "barycentric",
    "epoch": "J2000"
  },
  "shell": {
    "inner_radius_ly": 0.0,
    "outer_radius_ly": 1.0,
    "expansion_index": 0
  },
  "source": {
    "position": [0.0, 0.0, 0.0],
    "distance_ly": 0.0,
    "direction": [0.0, 0.0, 1.0]
  },
  "observation_time": "2026-01-01T00:00:00Z",
  "estimated_source_time": null,
  "signal_delay_years": null,
  "payload": {},
  "confidence": 0.0,
  "provenance": {},
  "uncertainty": {}
}
```

## Architecture

```text
Input adapters
    -> observation normalizer
    -> coordinate/time resolver
    -> light-travel model
    -> spatial shell index
    -> immutable snapshot store
    -> query API and visualization
```

## MVP

1. Define an origin and reference frame.
2. Accept local and remote observations.
3. Normalize observations into a common schema.
4. Estimate distance, direction, and signal delay where possible.
5. Store observations in expanding shell layers.
6. Expose queries by radius, direction, time, and provenance.
7. Render a basic 2D/3D expanding-space view.
8. Mark observed, inferred, and unknown values separately.

## Initial repository layout

```text
src/starlight_input/
  models.py
  coordinates.py
  lightcone.py
  shells.py
  ingestion.py
  snapshots.py
  query.py
```

## Non-goals for the first version

- claiming faster-than-light communication;
- treating a remote observation as simultaneous with the origin;
- silently merging incompatible coordinate systems;
- presenting inference as direct measurement.
