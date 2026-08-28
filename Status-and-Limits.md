# Status and limits

WorldgenLib `0.1.0` has a working server-side hook implementation and a
documented API. The public source release is separate from this documentation
publication.

## Current status

| Area | Status |
| --- | --- |
| GenMaps seams | Implemented: nine map stages, generator wrappers, padding, force requests, and region finalization |
| GenTerra seams | Implemented: steps 0, 2, 4, 5, 7, 10, terrain finalization, and full terrain adapter |
| Post-process | Implemented: opt-out and floating-node cleanup rules |
| BlockLayers | Implemented: raise modifier, sea-level filter, and full-pass adapter |
| Shared state | Implemented: contexts, typed request data, moddata helpers, landform and region-map registries |
| Sampling | Implemented: coordinate-aware terrain and threshold queries with invalidation |
| Four-target seam matrix | 4 of 4, or 100%, at the library boundary |
| External consumer source migrations | 0 of 4 in the current workspace |
| Synthetic reference consumer | ExampleRiver builds against the API |
| Server evidence | Vintage Story `1.22.7` development environment, including a seed-42 smoke run |
| Full `1.22.0` through `1.22.7` runtime matrix | Pending |

The 100% figure means that every server-side mechanism observed in the four
reference consumers has an atomic hook or an explicit terminal adapter. It does
not mean that WorldgenLib changed those external repositories or verified them
in-game.

## Known limits

### Consumer migrations are not complete

The library has a destination for Rivers-Mod, VSRiverGen, Watersheds, and Terra
Prety mechanisms, but no adapted external source tree or consumer-specific
runtime result is included here. Each migration still needs source-owner
coordination, behavior comparison, and a fixed-seed server run.

### Canonical host composition needs a policy

The cooperative path preserves the vanilla initialization state and suppresses
duplicate canonical generation callbacks after the conflict gate. This avoids
two complete owners writing the same request. It is not a general proof that
WorldgenLib can compose with every foreign middleware or IL patch. Blocking
conflicts must remain visible and tested.

### Version coverage is incomplete

The implementation has been built and exercised against the Vintage Story
`1.22.7` reference environment while declaring a `1.22.0` game dependency. The
eight-version runtime matrix is still required before making a broad support
claim.

### BlockLayers inline hooks depend on IL shape

The raise and sea-level hooks require a structural pattern in the target
Vintage Story method. WorldgenLib validates the pattern and fails registration
clearly when it is absent. The full-pass adapter is available for algorithms
that need complete ownership, but it also needs a version-specific runtime
fixture.

### Persistence and reload fixtures remain smaller than the API

The region-map format is namespaced, bounded, versioned, and attached to a real
`IMapRegion`, but a full native save and reload fixture remains release work.
The same applies to every native landform reload path.

### Sampler parity is structural, not a numeric guarantee

`TerrainSampler` uses the canonical WorldgenLib noise stack and exposes
consumer-owned modifiers. It has not yet been proven numerically equivalent to
every historical sampler fork, including Watersheds' implementation.

### Some diagnostics are intentionally limited

The API exposes hook and step reports. A complete live conflict fixture with a
loaded external consumer is still needed, and `CaptureOutput` remains
intentionally unimplemented.

## Release criteria

A stronger public release should add:

- at least one real author-owned consumer migration;
- fixed-seed runtime scenarios for all four target consumers where source is
  available;
- the complete Vintage Story version matrix;
- native region-map persistence and landform reload fixtures;
- explicit policies for incompatible river providers and foreign full-pass
  owners;
- a documented source manifest and packaged mod artifacts.
