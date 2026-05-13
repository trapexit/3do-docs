# Zone Data Streaming for a Three-Dimensional Video Environment

**Patent:** US 5,577,180

## Summary

This patent supports continuous navigation through an audio/video or three-dimensional program whose complete asset set is too large for working memory. The environment is divided into zones and subzones. Neighboring zones share an overlap region, and entering that shared subzone gives the system time to load the destination zone before the user crosses fully into it.

The data organization associates presentation data with zones, tracks the user's current location, and initiates loads based on permitted transitions. Overlap is both a spatial design tool and a scheduling window: the current zone remains usable while the next zone's imagery, sound, or other program data replaces no-longer-needed data. The disclosure also addresses zone layouts, transition choices, and storage-to-memory transfer.

## Key ideas

- Partition a large environment into independently loadable zones.
- Define shared subzones between neighbors so traversal predicts the next data set.
- Stream the next zone during the overlap to hide media latency and memory replacement.

## Scope and significance

The claims focus on zone/subzone organization, detecting movement into overlaps, and loading destination data in response. The approach provides seamless interactive worlds under tight memory and storage-bandwidth constraints.
